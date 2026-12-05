# Speech-to-speech warm transfer (Inworld Realtime on jambonz)

The same warm transfer as the main README, but the agent is a speech-to-speech
model instead of a text LLM: jambonz's `llm` verb bridges the call to Inworld
Realtime, which does STT, the dialogue and TTS in one session. The human still
decides by voice, the briefing is still pre-rendered, and the caller still hears
hold music while the human's phone rings.

```
caller ──SIP──▶ jambonz (FreeSWITCH + drachtio)
                  │
                  ├─ llm verb ──▶ Inworld Realtime (groq/openai/gpt-oss-120b, TTS-2 Flash)
                  │                 STT + dialogue + TTS in one socket, ~300 ms turn latency
                  │
                  └─ worker (Node, WebSocket app + HTTP hook server)
                       GET  /transfer-start  → [config(onHoldMusic), transfer(warm)]
                       POST /confirm         → play(intro, brief, outro) + gather(digit)
                       POST /confirm-done    → 1 = bridge, 3 = caller back
```

The worker keeps two faces: the WebSocket endpoint that runs the conversation
(`/voice-agent`) and a plain HTTP hook server that produces the transfer verbs.
That split is not cosmetic — it is what makes the warm transfer survive.

## The three traps

### 1. Never send the transfer verb from the WebSocket session

A `transfer` verb sent from the live WS session starts the transfer and then the
worker's turn ends, the session closes, and jambonz tears the parked task down:

```
CallSession:exec starting task #3:2: transfer
runWarmParked: fallback hold loop start
runWarmParked: transfer task killed — aborting
```

The caller sits in hold music, the human's phone never rings. Send the verbs
from an **HTTP app** instead: the WS session redirects (`session.redirect`) to
`/transfer-start`, that app returns `[config, transfer]` and stays alive for the
duration of the transfer. Keep the WS session open while the transfer runs.

### 2. The dialled number must be in a format the carrier accepts

Easybell accepts `+49…` and `0049…` and rejects the bare national form:

```
sip:+4915…@<gateway>    → 180 Ringing → 200 OK
sip:004915…@<gateway>   → 180 Ringing → 200 OK
sip:4915…@<gateway>     → 404, transfer aborted
```

`SingleDialer: exec outdial failure 404` in the feature-server log is this
mistake, not a trunk problem. The SIP user part keeps the `+`; do not strip it.

### 3. The model calls tools on its own

Asked "what day is it today?", the model called the transfer tool. Prompt
wording does not reliably prevent this — guard the tool in code:

```js
const explicit = /(verbinden|weiterleit|durchstell)|mit\s+(einem\s+)?(mitarbeiter|chef)\s+sprechen/i
  .test(lastUserUtterance);
if (!explicit) return {hinweis: 'Nicht weiterleiten. Beantworte die Frage selbst.'};
```

The deterministic keyword gate stays as a second path; the guard makes sure the
model cannot bypass it.

## The briefing is pre-rendered, not synthesised in the confirm hook

The confirm hook is the worst place for a TTS call: it runs while the human is
waiting, and a failure there is silent. Render the briefing once, cache it by
hash, and serve it as a file:

```js
async function briefFile(text) {
  const hash = sha1(text).slice(0, 16);
  const file = `/opt/worker/briefs/${hash}.mp3`;
  if (!exists(file)) {
    const r = await fetch('https://api.inworld.ai/tts/v1/voice', {
      method: 'POST',
      headers: {Authorization: `Bearer ${KEY}`, 'Content-Type': 'application/json'},
      body: JSON.stringify({
        text,
        voice_id: VOICE,
        model_id: 'inworld-tts-2-flash',
        audio_config: {audio_encoding: 'MP3', sample_rate_hertz: 24000},
      }),
    });
    writeFileSync(file, Buffer.from((await r.json()).audioContent, 'base64'));
  }
  return `${PUBLIC_BASE}/briefs/${hash}.mp3`;
}
```

Start it while the phone is still ringing (`prefetchBrief` on the caller's
transcript), so the file is ready before the human picks up. The confirm hook
then only returns `play` verbs — no synthesizer, no parsing, nothing to fail.

## Measurements

Same model (`groq/openai/gpt-oss-120b`, `reasoning.effort=LOW`), same voice
(Inworld TTS-2 Flash), measured as *caller stops speaking → first audio out*.
jambonz reports this itself in the `llm` task (`latency.first_audio_ms`), so it
is the same anchor as the Pipecat/LiveKit stack.

| run | n | median | min | max |
|---|---|---|---|---|
| production prompt (13,417 chars) | 5 | 307 ms | 294 | 367 |
| lab prompt (1,137 chars) | 5 | 323 ms | 289 | 694 |
| LiveKit + Pipecat, same model | 21 | 298 ms | 278 | 660 |

Two takeaways: the stack is within ~25 ms of the LiveKit/Pipecat path, and the
system prompt length is not the lever it looks like — 12× more input changed the
median by noise, not by tens of milliseconds.

## Cost per minute

Inworld Creator plan rates ($25/mo, rates from inworld.ai/pricing):
TTS-2 Flash **$10 / 1M chars**, STT 1 **$0.10 / hour**, LLM inference
**from $0.07 / 1M input tokens**.

| item | assumption per call minute | USD |
|---|---|---|
| TTS-2 Flash | 500 characters spoken by the agent | 0.0050 |
| STT 1 | one minute of caller audio | 0.0017 |
| gpt-oss-120b | ~5,600 input / ~320 output tokens (8 turns) | ~0.0005 |
| **total** | | **~0.0072 ≈ 0.72 US¢** |

At 700 characters per minute the agent side grows to $0.0070 and the total is
~0.92 US¢. Output tokens are billed separately, so treat the LLM line as an
estimate, not a quote. The briefing adds one TTS request per transfer
(~200–400 characters), cached across calls with the same text.

## Checklist

- [ ] `INWORLD_TTS_MODEL=inworld-tts-2-flash` — the session update carries it
- [ ] `reasoning.effort=LOW` in `providerData.text_generation_config`
- [ ] transfer verbs come from an HTTP app, never from the WS session
- [ ] dialled number keeps its `+`
- [ ] transfer tool guarded by an explicit-request check
- [ ] briefing pre-rendered and served as a file
- [ ] `MESSWERT E2E` / `first_audio_ms` logged per turn
