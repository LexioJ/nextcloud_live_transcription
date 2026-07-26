<!--
  - SPDX-FileCopyrightText: 2025 Nextcloud GmbH and Nextcloud contributors
  - SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Machbarkeitsbericht: WhisperLiveKit als ASR-Backend für Live Captions in Nextcloud Talk

**Stand:** 2026-07-26 · **Basis:** `live_transcription` 2.1.2 (Commit `fef2306`), WhisperLiveKit `main`

## 1. Zusammenfassung

**Die Anbindung ist machbar, aber nicht durch Konfiguration allein.** WhisperLiveKit (WLK)
spricht nicht das Vosk-WebSocket-Protokoll, das `ex_app/lib/transcriber.py` implementiert.
Es braucht einen Protokoll-Adapter: eine neue Backend-Klasse (geschätzt 250–350 Zeilen) plus
kleinere Anpassungen an vier bestehenden Dateien.

**Eine komplett eigenständige ExApp trägt dagegen nicht.** Nextcloud Talk hat die App-ID
hart verdrahtet. Eine App unter anderem Namen bekommt den Caption-Button nie zu sehen
(Details in Abschnitt 5). Realistisch sind nur ein Fork unter derselben ID — oder, deutlich
besser, eine Backend-Abstraktion upstream.

Die vier Endpunkte der Nextcloud-Seite, die Rückgabe der Transkripte an Talk und der gesamte
WebRTC-/HPB-Teil bleiben in jedem Szenario unverändert. Ausgetauscht wird ausschließlich die
Strecke zwischen ExApp und Spracherkennung.

## 2. Ist-Architektur

Die App ist **keine PHP-App und kein Talk-Bot**, sondern eine AppAPI-**ExApp**: ein
eigenständiger Container mit reinem Python/asyncio-Code unter `ex_app/lib/`. Die Bedien-
oberfläche liegt in Talk selbst; die ExApp stellt nur eine REST-API und tut die eigentliche
Arbeit.

Der Audioweg:

1. `spreed_client.py` meldet sich als *interner* Client am High-Performance-Backend (HPB) an
   und fordert für jeden Audio-Publisher ein WebRTC-Angebot an.
2. In `spreed_client.py:1134` (`@pc.on("track")`) wird der eingehende Track in einen
   `AudioStream` (`audio_stream.py`) verpackt.
3. `spreed_client.py:1153` erzeugt **pro sprechendem Teilnehmer** einen eigenen
   `VoskTranscriber` — also eine eigene WebSocket-Verbindung zum ASR-Backend.
4. `transcriber.py` ist der **einzige** ASR-Pfad im gesamten Projekt. Er sendet rohes PCM
   und empfängt Vosk-JSON.
5. Die Transkripte laufen über eine `asyncio.Queue` nach `spreed_client.py:541`
   (`send_transcript`) und gehen als HPB-Signaling-Nachricht an jeden Teilnehmer, der
   Captions aktiviert hat:

   ```json
   {"type": "transcript", "final": true, "langId": "de",
    "message": "…", "speakerSessionId": "…"}
   ```

Das mitgelieferte Backend `vosk_server.py` läuft als zweiter supervisord-Prozess
(`[program:vosk_server]`) im selben Container und lässt sich über
`LT_DISABLE_INTERNAL_VOSK` abschalten.

**Wichtig für das Verständnis:** Die Sprecher-Zuordnung entsteht aus der WebRTC-Session
(`speaker_session_id`), **nicht** aus Diarisierung. WLKs Diarisierungs-Funktion wird hier
also nicht gebraucht und sollte ausgeschaltet bleiben — sie würde nur Rechenzeit kosten.

## 3. Protokollvergleich

Das ist der Kern der Prüfung. Fünf Unterschiede stehen einer reinen Konfigurationslösung
im Weg:

| Punkt | Vosk (`transcriber.py`) | WhisperLiveKit `/asr` | Lösung |
|---|---|---|---|
| **Handshake** | Text-Frame `{"config":{"sample_rate":48000,"language":…}}` (Z. 59–67) | keiner — Sprache als Query-Parameter `?language=de`; der Server liest ausschließlich `receive_bytes()` | Query-Parameter statt Config-Frame; **kein** Text-Frame senden, der bricht die Empfangsschleife |
| **Samplerate** | 48 kHz s16le mono (Z. 186–197) | 16 kHz s16le mono (mit `--pcm-input`) | Resampling via `av.AudioResampler` — `av` ist bereits Dependency |
| **Ablauf** | strikt lock-step: `send()` → `recv()` pro Chunk unter Lock (Z. 210–214) | Ergebnisse werden asynchron gepusht, **nicht** 1:1 pro Chunk | Sende- und Empfangstask trennen |
| **Nutzlast** | `{"partial": …}` / `{"text": …}`, inkrementell (Z. 228–240) | `{"lines":[…], "buffer_transcription": …}` — vollständiger kumulativer Zustand je Nachricht (alternativ `mode=diff`) | clientseitiges Diffing gegen den zuletzt gesendeten Stand |
| **Sprachwechsel** | `{"config":{"language":…}}` im laufenden Stream (Z. 99–162) | pro Verbindung fix | Reconnect, ohne den `AudioStream` fallenzulassen |

Weitere, kleinere Abweichungen:

- **Stream-Ende:** Vosk erwartet den Text-Frame `{"eof": 1}` (Z. 285). WLK erwartet ein
  **leeres Binärframe** und antwortet mit `{"type": "ready_to_stop"}`.
- **Begrüßung:** WLK schickt als erste Nachricht `{"type":"config","useAudioWorklet":…,"mode":…}`.
  Die muss der Adapter überlesen können.
- **Authentifizierung:** WLK kennt optional `?token=` bzw. `Authorization: Bearer` bei
  `--api-token`. TLS ließe sich über das vorhandene `utils.get_ssl_context` abbilden.

### Zur Nutzlast-Abbildung

Das ist der konzeptionell heikelste Punkt, deshalb ausführlicher. Talk erwartet inkrementelle
Nachrichten mit einem `final`-Flag: `final=false` ersetzt die laufende Zeile, `final=true`
schreibt sie fest. WLK liefert im Modus `full` dagegen jedes Mal den **kompletten** Zustand.

Die Abbildung lautet also:

- Merken, wie viele `lines` bereits als `final=true` rausgegangen sind.
- Neu hinzugekommene, festgeschriebene `lines` → je eine Nachricht mit `final=true`
  (und nur diese in `translate_queue_input` einspeisen, genau wie im Vosk-Pfad Z. 253–260).
- `buffer_transcription` → `final=false`, gedrosselt über das vorhandene
  `MIN_TRANSCRIPT_SEND_INTERVAL` (Z. 241).

`mode=diff` würde das Diffing scheinbar ersparen, koppelt den Adapter aber enger an WLK-Interna
und macht ihn empfindlich gegen verlorene Zwischenzustände. Für einen robusten Adapter ist
`mode=full` mit eigenem Diffing die sicherere Wahl.

## 4. Folgeprobleme jenseits des Protokolls

**Sprachliste.** `models.py:459` leitet `VOSK_SUPPORTED_LANGUAGE_MAP` aus den vorhandenen
Vosk-Modellordnern ab. Diese Liste speist `GET /api/v1/languages` (`main.py:253`),
`/capabilities` (`main.py:276`) **und** die Eingabevalidierung (`main.py:105`). Mit Whisper
als Backend ist sie sachlich falsch — sie müsste vom aktiven Backend kommen.

**Ausnahmetyp.** `livetypes.py:116` definiert `VoskException`; gefangen wird sie in `main.py`,
`service.py` und `spreed_client.py`. Für ein zweites Backend braucht es eine Basisklasse
(`TranscriberException`), wobei `VoskException` als Unterklasse erhalten bleiben sollte, damit
kein bestehender `except`-Block bricht.

**Ressourcenverbrauch.** Eine WLK-Verbindung je *sprechendem* Teilnehmer gegen eine geteilte
Engine. Vosk skaliert über einen CPU-Threadpool (`LT_MAX_WORKERS`) und ist genügsam; Whisper
ist es nicht. Bei mehreren gleichzeitigen Sprechern sind VRAM-Bedarf und Latenz das
eigentliche Betriebsrisiko — nicht das Protokoll. Das gehört vor einem Produktiveinsatz
gemessen, nicht geschätzt.

**Halluzinationen auf Stille.** Whisper erfindet bei Stille gern Text. Das Vosk-Pendant im
Code ist der `"the"`-Filter (`transcriber.py:237`). WLK bietet dafür die besseren Werkzeuge:
`status: "no_audio_detected"` als explizites Signal und die eingebaute VAD — `--no-vad`
sollte also **nicht** gesetzt werden.

**Container-Größe.** Das `Dockerfile` baut Kaldi und die Vosk-API aus dem Quelltext. Das
kostet mehrere Gigabyte und viel Buildzeit und wäre bei reinem WLK-Betrieb überflüssig.

## 5. Zur Frage einer eigenen ExApp

Dieser Abschnitt bestimmt die Projektstrategie, deshalb steht er auf verifizierten Fakten.

### Die harte Sperre

In `nextcloud/spreed`, `lib/Service/LiveTranscriptionService.php:46`:

```php
$exApp = $appApiPublicFunctions->getExApp('live_transcription');
```

Die App-ID ist ein String-Literal. Zusätzlich prüft Zeile 353 die Antwort von `/capabilities`
auf genau diesen Schlüssel:

```php
if (!isset($capabilities['live_transcription'])) {
```

Die ExApp baut diesen Schlüssel aus `os.environ['APP_ID']` (`main.py:269`). Die App-ID muss
also buchstäblich `live_transcription` lauten — an zwei unabhängigen Stellen.

Talk ruft dabei (verifiziert in derselben Datei):

| Endpunkt | Zeile |
|---|---|
| `POST /api/v1/call/transcribe` | 119, 140 |
| `GET /api/v1/languages` | 155 |
| `POST /api/v1/call/set-language` | 183 |
| `POST /api/v1/translation/set-target-language` | 307 |
| `GET /capabilities` | 338 |

*(Die ExApp stellt zusätzlich `POST /api/v1/call/leave` bereit; dieser Endpunkt wird von
`LiveTranscriptionService.php` nicht aufgerufen — den Aufrufer habe ich nicht verifiziert.)*

**Konsequenz:** Eine App mit eigener ID ist ohne Patch an Talk unbenutzbar. Und weil zwei
ExApps dieselbe ID nicht gleichzeitig beanspruchen können, ist ein Fork immer nur *statt*,
nie *neben* der offiziellen App installierbar.

### Wie viel wäre überhaupt neu?

Zeilenzahlen aus `wc -l ex_app/lib/*.py`:

| Bereich | Zeilen | Bei WLK-Backend |
|---|---:|---|
| `transcriber.py` + `vosk_server.py` | 490 | **austauschbar** |
| `spreed_client.py` (HPB-Signaling, WebRTC, ICE, Zustellung) | 1452 | unverändert |
| Übersetzungs-Stack (`meta_translator`, `ocp_translator`, `atranslator`) | 767 | unverändert |
| `models.py` | 459 | Sprachliste anzupassen |
| `service.py`, `main.py` | 640 | nahezu unverändert |
| Rest (`livetypes`, `logger`, `utils`, `constants`, …) | 536 | unverändert |
| **Summe** | **4344** | |

Austauschbar sind also **490 von 4344 Zeilen — rund 11 %**. Ein Greenfield-Projekt würde die
übrigen 89 % nachbauen, darunter ausgerechnet das WebRTC-/HPB-Signaling: der mit Abstand
aufwendigste und fehleranfälligste Teil.

### Lizenz

Die App steht unter AGPL-3.0-or-later; ein Fork bleibt AGPL. Für eine spätere Übergabe an
Nextcloud sind saubere DCO-Sign-offs (`Signed-off-by:`) von der ersten Zeile an wichtig —
das nachträglich zu bereinigen ist mühsam.

### Empfehlung

**1. Upstream-PR mit Backend-Abstraktion** — klar zu bevorzugen.
Eine `ATranscriber`-ABC analog zum bereits vorhandenen `atranslator.py::ATranslator`,
Backend-Wahl über `LT_ASR_BACKEND`, Vosk bleibt Default. Das Muster existiert im Projekt
schon, bestehende Installationen ändern sich nicht, und die Frage einer „Übergabe an
Nextcloud" erübrigt sich, weil der Code direkt dort landet. Kein dauerhafter Wartungsaufwand.

**2. Fork unter derselben App-ID.**
Funktioniert sofort und ohne Absprache, aber man erbt dauerhaft 1452 Zeilen HPB-/WebRTC-Code
und muss bei jedem Upstream-Release nachziehen. Als Community-Projekt tragfähig, aber teuer.

**3. Shim-Prozess.**
Ein kleiner Proxy, der zur App das Vosk-Protokoll spricht und upstream WLK. Null Änderung am
App-Code, dafür ein zusätzlicher Prozess — und die über `/capabilities` gemeldete Sprachliste
bliebe die von Vosk und damit falsch. Taugt als Proof of Concept oder Zwischenlösung.

Als Präzedenzfall lohnt ein Blick auf `codemyriad/kyutai_transcription`: dort wurde bereits
ein alternatives Transkriptions-Backend für Talk gebaut. Wie dort mit der ID-Sperre umgegangen
wurde, ist noch nicht geprüft, dürfte für die Entscheidung aber aufschlussreich sein.

## 6. Betriebshinweise WhisperLiveKit

Start passend zu diesem Einsatzzweck:

```bash
wlk --model small --language de --pcm-input --host 0.0.0.0 --port 8000
```

- `--pcm-input` ist gesetzt: rohes PCM statt WebM, kein ffmpeg-Subprozess je Verbindung,
  geringste Latenz. Die ExApp muss dann von 48 kHz auf 16 kHz resampeln.
- `--diarization` bewusst **aus** — die Sprecher-Zuordnung kommt aus der WebRTC-Session.
- `--no-vad` **nicht** setzen — die VAD hilft gegen Halluzinationen auf Stille.
- `--backend` nach Hardware wählen (`faster-whisper` als solide Vorgabe).

**Zur bestehenden Naht:** `LT_DISABLE_INTERNAL_VOSK=true` zusammen mit einem
`LT_VOSK_SERVER_URL`, das auf WLK zeigt, ist der vorgesehene Weg zu einem externen Backend —
er **reicht hier aber nicht**, weil das Protokoll abweicht. Die Variablen sind die richtige
Stelle, nur eben nicht das ganze Werkzeug.

**Lizenz:** WLK-Code ist MIT. Das SimulStreaming-Backend steht jedoch unter PolyForm
Noncommercial. Für kommerziellen Einsatz ist ein anderer Backend-Typ zu wählen
(z. B. `--backend faster-whisper`).

## 7. Aufwandsschätzung

Grobe Hausnummern für eine Person, die sich in den Code eingearbeitet hat. Ohne Puffer für
Review-Runden.

| Option | Aufwand | Zu testen |
|---|---|---|
| **1 — Upstream-Abstraktion + WLK-Backend** | 4–7 PT | Vosk-Pfad unverändert lauffähig (Regression); WLK-Pfad mit 1 und mit ≥3 gleichzeitigen Sprechern; Sprachwechsel im laufenden Call; Teilnehmer verlässt Call mitten im Satz; `/capabilities` und `/api/v1/languages` melden die Sprachen des aktiven Backends |
| **2 — Fork** | 3–5 PT initial | wie oben, plus dauerhafter Merge-Aufwand bei jedem Upstream-Release |
| **3 — Shim** | 1–2 PT | Protokolltreue in beide Richtungen; Verhalten bei Verbindungsabriss upstream; bewusst akzeptiert: falsche Sprachliste |

Der Löwenanteil in Option 1 steckt nicht im Adapter selbst, sondern in der Umstellung der
Sprachlisten-Herkunft und im Testen unter Last.

## 8. Offene Punkte

Diese Punkte sind aus dem Quelltext allein nicht zu beantworten und brauchen einen Testlauf:

1. **Latenz Ende-zu-Ende** im Vergleich zu Vosk, unter realistischer Teilnehmerzahl.
2. **VRAM je gleichzeitigem Sprecher** — bestimmt, ob eine geteilte WLK-Instanz für Talk
   überhaupt praktikabel ist oder ob es eine Obergrenze/Warteschlange braucht.
3. **Verhalten bei Verbindungsabriss** zur WLK-Instanz mitten im Call: Der Vosk-Pfad hat dafür
   Retry-Logik in `service.py`; ob die für ein entferntes Backend ausreicht, ist offen.
4. **Qualität der `final`-Abgrenzung**: Wie stabil WLK Zeilen festschreibt, entscheidet
   darüber, wie ruhig die Untertitel in Talk wirken. Das ist eine Wahrnehmungsfrage und nur
   im echten Call zu beurteilen.

## Quellen

- Quelltext dieses Repos, Commit `fef2306`
- [`nextcloud/spreed` → `lib/Service/LiveTranscriptionService.php`](https://github.com/nextcloud/spreed/blob/main/lib/Service/LiveTranscriptionService.php)
- [WhisperLiveKit](https://github.com/QuentinFuxa/WhisperLiveKit)
- [Admin-Handbuch: Live Transcription](https://docs.nextcloud.com/server/stable/admin_manual/ai/app_live_transcription.html)
- [`nextcloud/spreed#15026` – Live transcription followup](https://github.com/nextcloud/spreed/issues/15026)
