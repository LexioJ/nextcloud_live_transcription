<!--
  - SPDX-FileCopyrightText: 2025 Nextcloud GmbH and Nextcloud contributors
  - SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Feature-Request-Entwurf (zum Posten in nextcloud/live_transcription)

Formuliert nach `.github/ISSUE_TEMPLATE/feature-request.md`.
Vorherige Recherche: kein bestehendes Issue zu diesem Thema — siehe Abschnitt „Recherche" unten.

- **Title:** `[feat]: Pluggable speech-to-text backend (allow WhisperLiveKit and other engines alongside Vosk)`
- **Label:** `enhancement`

---

## Describe the feature you'd like to request

Today the app is tied to Vosk. `ex_app/lib/transcriber.py` speaks the Vosk WebSocket protocol
directly, and `LT_VOSK_SERVER_URL` + `LT_DISABLE_INTERNAL_VOSK` only help if the remote server
also speaks that exact protocol. I'd like the speech-to-text backend to become pluggable, so a
self-hosted engine such as [WhisperLiveKit](https://github.com/QuentinFuxa/WhisperLiveKit) can
be used without forking the app.

My use case: we already run a WhisperLiveKit instance for other transcription workloads on a
shared GPU. Pointing Talk's live captions at that same instance would avoid running a second,
largely redundant ASR stack, and would give us Whisper's language coverage for the languages
where the Vosk models are weaker. More generally, decoupling the engine would let admins pick
whatever fits their hardware, language needs and licensing constraints.

Concretely I'd propose:

1. An `ATranscriber` abstract base class in `ex_app/lib/`, mirroring the existing
   `atranslator.py::ATranslator` pattern already used for translation providers. The implicit
   contract `VoskTranscriber` already has — `connect()`, `start(stream)`, `set_language(lang)`,
   `shutdown()` — is very close to what such an ABC would need.
2. A factory selecting the implementation from an env var (e.g.
   `LT_ASR_BACKEND=vosk|whisperlivekit`), with **Vosk remaining the default** so existing
   deployments are unaffected.
3. Each backend exposing its own supported-language map, so `GET /api/v1/languages`, the
   validation in `main.py:105` and `/capabilities` stop being derived from the Vosk model list
   (`models.py::VOSK_SUPPORTED_LANGUAGE_MAP`) and report what the active backend actually
   supports.
4. `livetypes.py::VoskException` generalised to a `TranscriberException` base, keeping
   `VoskException` as a subclass so the existing `except` blocks in `main.py`, `service.py` and
   `spreed_client.py` keep working.

For reference, these are the concrete differences a WhisperLiveKit implementation would have to
bridge. I list them mainly to show why a config-only solution isn't possible:

| | Vosk (current) | WhisperLiveKit `/asr` |
|---|---|---|
| Handshake | text frame `{"config": {"sample_rate": 48000, "language": …}}` | none; language is a query parameter, and the server only reads binary frames |
| Sample rate | 48 kHz s16le mono | 16 kHz s16le mono (with `--pcm-input`) |
| Flow | strict lock-step `send()` → `recv()` per chunk | results are pushed asynchronously, not one per chunk |
| Payload | `{"partial": …}` / `{"text": …}`, incremental | `{"lines": [...], "buffer_transcription": …}`, full cumulative state (or `mode=diff`) |
| Language switch | `{"config": {"language": …}}` mid-stream | fixed per connection, requires a reconnect |
| End of stream | `{"eof": 1}` text frame | empty binary frame, answered with `{"type": "ready_to_stop"}` |

The resampling can reuse `av.AudioResampler` (`av` is already a dependency), and the cumulative
payload can be diffed client-side into the existing `Transcript(final=bool)` contract — so
nothing changes for Talk, and `spreed_client.py::send_transcript` stays untouched.

Two things worth flagging up front rather than glossing over:

- Speaker attribution already comes from the WebRTC session (`speaker_session_id`), so
  WhisperLiveKit's diarization would stay off.
- Resource usage per concurrent speaker is very different from Vosk's CPU thread pool. I'd treat
  that as a documentation and admin-guidance matter rather than a design blocker, but it does
  need measuring before anyone runs this in production.

I'd be glad to implement this and open a PR. I'm asking first because the shape of the
abstraction is a maintainer call, and I'd rather agree on the direction than send an unsolicited
refactor of the transcription path.

## Describe alternatives you've considered

- **A protocol shim** that speaks the Vosk protocol towards the app and the WhisperLiveKit
  protocol upstream. This needs no changes here at all, but it adds another process to deploy,
  and the language list advertised via `/capabilities` would still be the Vosk one — wrong for
  the engine actually in use.
- **Maintaining a fork.** Since Talk hardcodes the ExApp id
  (`LiveTranscriptionService.php:46`, `getExApp('live_transcription')`, plus the
  `$capabilities['live_transcription']` check at line 353), a fork can only be installed
  *instead of* this app, never alongside it. It would also duplicate the ~1.5k lines of
  HPB/WebRTC handling in `spreed_client.py` — by far the hardest part of this app, and the part
  I have no interest in maintaining separately.
- **A separate ExApp with its own id.** Not viable without a change in Talk, for the same
  hardcoded-id reason.
- **Replacing Vosk outright.** Not proposed. Vosk is lightweight, CPU-friendly and the right
  default for many installations. This request is about adding a choice, not removing one.

I searched the issues here and in `nextcloud/spreed` before filing and didn't find a prior
request for this; apologies if I missed one.

---

## Recherche (nicht Teil des Issues)

Geprüft am 2026-07-26 über die GitHub-Such-API — die Weboberfläche ignorierte die
Volltext-Query und lieferte stets die vollständige Issue-Liste, ist also nicht belastbar.

| Abfrage | Ergebnis |
|---|---|
| `repo:nextcloud/live_transcription whisper` | 0 Treffer |
| `org:nextcloud whisperlivekit` | 0 Treffer |
| `repo:nextcloud/live_transcription backend in:title,body` | 5 Treffer, alle Installations-/Signaling-Probleme |
| `repo:nextcloud/spreed whisper in:title,body` | 2 Treffer: #8518 (Marktanalyse, Randnotiz), #9866 (Moderator-Option zum Abschalten) |

Alle Issues in `nextcloud/live_transcription` (#28–#88, offen und geschlossen) gesichtet. Die
einzigen offenen Feature-Requests dort sind #63 (Full transcript document) und #51 (ARM build).
`nextcloud/spreed#15026` („Live transcription followup") beschreibt den Talk↔ExApp-Ablauf,
erwähnt Backend-Alternativen aber nicht.

**Fazit: kein Duplikat.**
