# DVR Nogdor v2

Selbstgebautes, komplett lokales Werkzeug zum Bereinigen von FPV-DVR-Aufnahmen
(analoge Goggles, HDZero, Film). Alles läuft im Browser – **kein Upload, keine Cloud,
keine Lizenz, keine externen Libraries**.

## Starten

`index.html` mit Chrome, Edge oder Firefox öffnen (Doppelklick genügt). Kein Server, keine Installation.

## Wichtig: AVI funktioniert jetzt

Chrome/Edge/Firefox können die MJPEG-AVIs vieler FPV-Goggles **nicht** abspielen – die Datei
wurde geladen, blieb aber ausgegraut. DVR Nogdor erkennt `RIFF AVI` jetzt automatisch und
nutzt einen **eingebauten AVI/MJPEG-Decoder** (eigener RIFF-Parser + `createImageBitmap`).
Dabei werden die JPEG-Frames bei Bedarf einzeln dekodiert, der Speicher bleibt auch bei
großen 74-MB-Clips niedrig. Das PCM-WAV-Audio aus der AVI wird übernommen.

## Modus „Regenbogen" – der große Qualitätssprung für deine AVI

Deine `PICT0004.AVI` hat über den **ganzen Frame** Regenbogen-Streaks und Farbbluten. Die
klassische Block-Reparatur kann das nicht heilen, weil nicht einzelne Blöcke, sondern die
gesamte Farbebene zerstört ist. Der neue Modus macht das:

- Die **Helligkeit (Luma)** bleibt aus dem aktuellen Frame – Detail und Bewegung bleiben erhalten.
- Die **Farbe (Cb/Cr)** wird als **Median aus mehreren Nachbarframes** rekonstruiert
  (Temporal-Radius 1–8, Standard 4). Die Streaks wechseln von Frame zu Frame, die echte
  Farbe bleibt – der Median eliminiert sie.
- OSD-Blöcke werden ausgenommen, damit die Anzeige scharf bleibt.
- Optional kann auch die Helligkeit gemittelt werden (gegen weiße Streifen).
- Sättigung regelt, wie viel Farbe zurückgeholt wird (Standard 115 %).

**Bei geladenen AVI-Dateien wird dieser Modus automatisch aktiviert.**

Ergebnis am echten Material (Frame 500): Die bunten Streaks sind praktisch verschwunden,
die Szene ist klar erkennbar. Preset **Regenbogen AVI** lädt die passenden Werte inkl. 2× Upscale.

## AUTO-Modus (neu)

- Checkbox **AUTO-Modus** ist standardmäßig an; beim Laden einer Datei werden die optimalen
  Einstellungen gesetzt.
- Bei analogen AVI-DVRs: Regenbogen-Reparatur, OSD-Schutz, 2× KI-Superresolution, Autokontrast,
  Sättigung 115 %. Die Helligkeitsmittelung bleibt aus, weil sie bei Bewegung verwischt.
- Big-Button **🚀 Auto-Veredeln** führt Analyse und Export in einem Rutsch aus.
- Der Viewer zeigt jetzt das **fertige, hochskalierte Ergebnis** im Vergleich zum Original –
  der Unterschied ist deutlich sichtbar.

## KI-Superresolution ohne API-Key (neu)

Neuer Skalierfilter **„KI-Multi-Frame-Superresolution (lokal)"**:

- Kein API-Key, kein Modell-Download, kein Cloud-Service – läuft komplett im Browser.
- Für jedes hochgelöste Pixel werden **mehrere Nachbarframes subpixel-genau ausgerichtet**
  (Block-Matching auf 3×3-Raster) und per robuster Mittenwahl zusammengeführt.
- Dadurch werden echte Details aus mehreren Frames kombiniert, statt ein einzelnes Bild
  einfach zu interpolieren – das ist das Prinzip klassischer Multi-Frame-Superresolution.
- **KI-Schärfe** (0–100 %) hebt die rekonstruierten Details hervor ( Auto: 20 % – zu viel Schärfe
  verstärkt bei Analog-Material das Rauschen).
- Wichtig: Die Superresolution arbeitet auf den **bereinigten** Frames, nicht auf den rohen – sonst
  würden die Regenbogen-Fehler wieder eingebaut und verstärkt.
- Neues Preset **KI Superres 2×**, kombinierbar mit dem Regenbogen-Modus.
- Bei deinen 640×480-AVIs ergibt 2× eine 1280×960-Ausgabe.

Weitere neue Funktionen:
- **🖼 Aktuelles Frame als PNG** speichern (Viewer-Inhalt, inkl. Reparatur und Upscale).
- **Ton-Lautstärke** −12 bis +12 dB für den Opus-Export.

## Upscaler & Bildqualität (neu)

Die Glitch-Reparatur läuft weiterhin in der kompakten Zielauflösung (schnell), danach wird das
fertige Bild in der gewünschten Ausgabeauflösung hochgerechnet und veredelt:

- **Upscale 1× / 1,5× / 2× / 3× / 4×** mit nativem Lanczos-ähnlichem Filter (`imageSmoothingQuality`)
  oder weicherem bikubischem / bilinearem Filter.
- **Feindetails aus Nachbarframes**: Die Nachbarbilder werden per Block-Matching ausgerichtet;
  stabile Details bleiben erhalten, zufälliges Rauschen wird gemittelt (temporale Detailfusion).
- **Rauschreduktion** mit Bewegungsgewichtung (schützt OSD und schnelle Bewegung).
- **Unsharp Mask** über eine nativ skalierte Weichzeichnung – schärft ohne künstliche Halo-Overtene.
- **Autokontrast** (1 %-Levels) und **Sättigung** regelbar.
- Neues Preset **Upscale HD** mit sinnvollen Standardwerten (2×, 30 % Denoise, 45 % Unsharp, 110 % Sättigung).

Getestet: synthetische 320×180-AVI → 640×360-Export mit Ton, Playback OK; echte 640×480-AVI
(3027 Frames) → Vorschau mit 2×-Kette in 0,7 s für 31 Frames.

## Neu in v2

- **Batch-Verarbeitung**: beliebig viele Dateien nacheinander laden und automatisch exportieren.
- **Frame-genaues Abtasten** statt Echtzeit-Wiedergabe – meist 10–30× schneller.
- **Schnitt**: Start/Ende über Zahlenfelder, Timeline-Griffe oder Tasten `A` / `B`.
- **Vier Engines**: Intelligent, Nur Farbe, Schnee & Dropouts, Film (Staub/Flecken).
- **Block-Matching**: Rekonstruktion aus bewegungskompensierten Nachbarblöcken gegen Geisterbilder.
- **Automatische OSD-Erkennung** (statische, kontrastreiche Blöcke) plus manuelle Ränder.
- **Räumlicher Staub-Filter** zusätzlich zur temporären Reparatur.
- **Standbild-Modus**: PNG/JPG laden und chromatische Streifen räumlich korrigieren.
- **Viewer**: vertikaler/horizontaler Split, Zoom, Blinkvergleich, Vollbild, Frame-Schritt.
- **Export-Optionen**: VP9/VP8, vier Qualitätsstufen, Opus-Bitrate, horizontales Spiegeln,
  Crop auf 16:9 / 4:3 / 1:1 / 2.39:1, Frame-Schritt 1–4.
- **Presets** (6 mitgeliefert + eigene, lokal gespeichert), helles/dunkles Design.
- **Statistik als CSV**, Sprung zur schlimmsten Stelle, Ergebnisliste mit Downloads.

## Workflow

1. Dateien in die Drop-Flotte ziehen (oder `🎲 Testclip`).
2. Preset wählen oder Parameter feinjustieren.
3. `▶ Analysieren & Vorschau` – Glitch-Score, Zeitleiste und Vorher/Nachher.
4. Start/Ende setzen, falls nur ein Teil bereinigt werden soll.
5. `⬇ Bereinigt exportieren` oder `📚 Alle Dateien nacheinander`.

## Parameter

| Einstellung | Wirkung |
|---|---|
| Modus | Intelligent = Allrounder; Nur Farbe = nur Chroma; Schnee = Helligkeit/Rauschen; Film = räumlicher Median |
| Stärke | Stärke der Korrektur (10–100 %) |
| Empfindlichkeit | Niedrig = nur deutliche Glitches, hoch = auch leichte Artefakte |
| Blockgröße | 4 px fein/langsam, 8 px Standard, 16 px für HDZero/grob |
| Bewegungsschutz | Unterdrückt Reparatur bei stark abweichenden Nachbarn (weniger Geisterbilder) |
| Block-Matching | Sucht die am besten passende Position im Nachbarframe |
| Auto-OSD | Erkennt statische OSD-Blöcke automatisch |
| Crop / Spiegeln | Bildausschnitt und horizontale Spiegelung vor der Reparatur |

## Technik

- Repair-Engine in JavaScript auf `ImageData`/Typed Arrays, rollender 3-Frame-Puffer.
- WebCodecs (`VideoEncoder` VP9/VP8, `AudioEncoder` Opus) mit selbstgeschriebenem EBML/WebM-Muxer.
- Fallback auf `MediaRecorder` + `canvas.captureStream()` (Echtzeit, leicht geringere Qualität).
- WebM/VP9 spielt in Chrome, Edge, Firefox, VLC. Für MP4 nur den Container umschließen:
  `ffmpeg -i eingang.webm -c copy ausgang.mp4`

## Fehlerbehandlung / Stabilität

- **Szenenwechsel- & Blitz-Schutz**: Wenn mehr als 55 % der Blöcke „anders" sind, wird der Frame
  als Schnitt erkannt und **unverändert** übernommen – ein harter Schnitt wird nicht als Glitch
  „weggebügelt". Die Reparaturstärke wird zusätzlich pro Frame an die gemessene Glitch-Schwere angepasst.
- **Signalgesundheit** berechnet sich jetzt aus dem Anteil tatsächlich reparierter Blöcke statt aus
  einem Score-Mittelwert – das ist auf echtem Material deutlich aussagekräftiger.
- Ein einzelner defekter JPEG-Frame lässt den Lauf **nicht** abbrechen: es wird der letzte
  gültige Frame weiterverwendet und nur einmalig eine Meldung ins Log geschrieben.
- Der gesamte Verarbeitungslauf ist in `try/finally` eingepackt – die Oberfläche bleibt auch bei
  einem unerwarteten Fehler bedienbar (keine dauerhaft ausgegrauten Knöpfe).
- Der AVI-Parser scannt bis zum Dateiende und erkennt Chunk-Köpfe auch dann, wenn der DVR
  zwischen den Frames mit `0x66` gefüllte 4-kB-Puffer einfügt (bei `PICT0004.AVI` war das der
  Grund, warum nur 1 statt 3041 Frames gelesen wurden). Videoframes werden zusätzlich am
  JPEG-Magic (`FF D8`) validiert, Audio-Fehlalarme innerhalb von Frames herausgefiltert.
- AVI-Streams werden geprüft; wenn nur wenige Frames erkannt werden, werden alle Videoströme übernommen.

## Grenzen

- Details, die im Analogsignal nie ankamen, können nicht zurückgeholt werden – es werden nur
  Artefakte aus Nachbarbildern rekonstruiert.
- AVI wird nur mit MJPEG-Video unterstützt (der Standard bei FPV-Goggles). Andere AVI-Codecs
  oder ungewöhnliche MKV/TS-Formate bitte vorher mit ffmpeg zu MP4/H.264 oder WebM umwandeln.
- Sehr lange Clips: das Abtasten speichert alle 2 Frames ein 160×90-Vorschaubild; der Export selbst streamt.

## Tastatur

`←` / `→` Frame · `A` Start · `B` Ende · `S` Split-Richtung · `F` Vollbild · `E` Export · `H` Hilfe · `Esc` Schließen

## Dateien

- `index.html` – komplette Anwendung
- `README.md` – diese Anleitung
