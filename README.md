# DVR Nogdor v2

Selbstgebautes, komplett lokales Werkzeug zum Bereinigen von FPV-DVR-Aufnahmen
(analoge Goggles, HDZero, Film). Alles läuft im Browser – **kein Upload, keine Cloud,
keine Lizenz, keine externen Libraries**.

## Starten

`index.html` mit Chrome, Edge oder Firefox öffnen (Doppelklick genügt). Kein Server, keine Installation.

Beim Laden einer Datei erscheint ein Vollbild-Ladefenster mit aktuellem Schritt und Abbrechen-Schaltfläche.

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

## AUTO-Modus

- Checkbox **AUTO-Modus** ist standardmäßig an; beim Laden einer Datei werden die optimalen
  Einstellungen gesetzt.
- Bei analogen AVI-DVRs: Regenbogen-Reparatur, OSD-Schutz, **2× Lanczos-Upscale**, Unsharp 40,
  sanfter Autokontrast mit S-Kurve, Auto-Weißabgleich, Klarheit 30 % und Sättigung 115 %. Die
  Helligkeitsmittelung bleibt aus, weil sie bei Bewegung verwischt.
- Big-Button **🚀 Auto-Veredeln** exportiert jetzt **direkt** mit diesen Einstellungen – kein
  doppelter Analyse-Durchlauf mehr, der bei langen Clips wie ein Hänger wirkte.
- Der Viewer zeigt das **fertige, hochskalierte Ergebnis** im Vergleich zum Original und
  zeichnet beim Umschalten von 2× auf 3×/4× (HiRes) automatisch neu.
- Für maximale Detailrekonstruktion: Preset **„DJI-Look (KI, AVI)"** (Multi-Frame-Superres).
- Für schwächere Rechner gibt es **„Schnellmodus (Low-End)"**: maximal 2×, keine
  Multi-Frame-Superres und keine teuren Schärfe-/Grading-Durchläufe. AUTO aktiviert ihn auf
  sehr schwacher Hardware automatisch (CPU/RAM-Merkmale des Browsers); er kann auch manuell
  ein- oder ausgeschaltet werden. Ausgabe-FPS lassen sich zusätzlich reduzieren.

## KI-Superresolution ohne API-Key (neu)

Neuer Skalierfilter **„KI-Multi-Frame-Superresolution (lokal)"**:

- Kein API-Key, kein Modell-Download, kein Cloud-Service – läuft komplett im Browser.
- Für jedes hochgelöste Pixel werden **mehrere Nachbarframes subpixel-genau ausgerichtet**
  (Block-Matching auf 3×3-Raster) und per robuster Mittenwahl zusammengeführt.
- Dadurch werden echte Details aus mehreren Frames kombiniert, statt ein einzelnes Bild
  einfach zu interpolieren – das ist das Prinzip klassischer Multi-Frame-Superresolution.
- **KI-Schärfe** (0–100 %) hebt die rekonstruierten Details hervor. Im DJI-Preset: 22 % –
  zu viel Schärfe verstärkt bei Analog-Material das Rauschen.
- Die Fusion nutzt **nur die Helligkeit** aus den Nachbarframes; die Farbe kommt aus dem bereits
  entfärbten Mittelframe. Dadurch können die Regenbogen-Fehler nicht zurückkehren.
- Unsharp Mask und Bildlook werden auch auf das Superres-Ergebnis angewendet.
- Wichtig: Die Superresolution arbeitet auf den **bereinigten** Frames, nicht auf den rohen.
- Presets: **KI Superres 2×**, **DJI-Look (KI, AVI)**, **HiRes 3× (AVI)**, **HiRes 4× Ultra (AVI)**.
- Bei deinen 640×480-AVIs ergibt 2× eine 1280×960-Ausgabe, 4× eine 2560×1920-Ausgabe.
- Geschwindigkeit (echtes PICT0004.AVI, 640×480, aktueller Bildlook): 2× Superres ≈ 4,1 s
  für 12 Frames; 4× HiRes ≈ 5,6 s für 9 Frames (jeweils inkl. Encode; abhängig von CPU/GPU).

Weitere neue Funktionen:
- **🖼 Aktuelles Frame als PNG** speichern (Viewer-Inhalt, inkl. Reparatur und Upscale).
- **Ton-Lautstärke** −12 bis +12 dB für den Opus-Export.

## Upscaler & Bildqualität (neu)

Die Glitch-Reparatur läuft weiterhin in der kompakten Zielauflösung (schnell), danach wird das
fertige Bild in der gewünschten Ausgabeauflösung hochgerechnet und veredelt:

- **Upscale 1× / 1,5× / 2× / 3× HiRes / 4× HiRes Ultra** mit nativem Lanczos-ähnlichem Filter
  (`imageSmoothingQuality`) oder weicherem bikubischem / bilinearem Filter.
- **Feindetails aus Nachbarframes**: Die Nachbarbilder werden per Block-Matching ausgerichtet;
  stabile Details bleiben erhalten, zufälliges Rauschen wird gemittelt (temporale Detailfusion).
- **Rauschreduktion** mit Bewegungsgewichtung (schützt OSD und schnelle Bewegung).
- **Unsharp Mask** über eine nativ skalierte Weichzeichnung – schärft ohne künstliche Halos.
- **Sanfter Autokontrast**: nur 55 % Levels plus 16 % S-Kurve – mehr Tiefe, ohne dunkle Szenen
  auszuwaschen.
- **Auto-Weißabgleich** (Grauwelt, 45 %) gegen den Grün-/Cyan-Stich analoger DVRs.
- **Klarheit / Mikrokontrast** (0–100 %, AUTO: 30 %): großflächige lokale Kontraste wie bei
  modernen Kameras, ohne die harten Halos einer reinen Unsharp Mask.
- **Temporale Luma-Beruhigung** im Regenbogen-Modus: entfernt Analogkorn auf statischen Flächen
  und schaltet bei Bewegung automatisch auf das Originalbild zurück.
- **Sättigung** regelbar; Preset **Upscale HD** (2×, 30 % Denoise, 45 % Unsharp, 110 % Sättigung).
- **Alle Bildregler aktualisieren den Viewer sofort** (entprellt): Klarheit, Schärfe, Sättigung,
  Weißabgleich, Autokontrast, Modus und Upscale-Stufe – kein erneutes Analysieren nötig.
- HiRes-Ausgaben werden intern auf max. 3840×2160 / 8,3 MP begrenzt; VP9-Level, Bitrate und
  Encoder-Queue werden automatisch passend gewählt.

Getestet mit `PICT0004.AVI` (3027 Frames, 640×480): AUTO-Export 3,3 s für 15 Frames
(2×, 1280×960, mit Ton); HiRes 4× → 2560×1920; Superres 2× → 1280×960;
Audio im Export: 0,5 s, 48 kHz, Opus, `<audio>` meldet 0,5 s. Das 4×-Preview wechselt
zuverlässig auf 2560×1920; Umschalten 2×/3×/4× wurde geprüft.

## Neu in v2

- **Batch-Verarbeitung**: beliebig viele Dateien nacheinander laden und automatisch exportieren.
- **Frame-genaues Abtasten** statt Echtzeit-Wiedergabe – meist 10–30× schneller.
- **Schnitt**: Start/Ende über Zahlenfelder, Timeline-Griffe oder Tasten `A` / `B`.
- **Fünf Engines**: Intelligent, Nur Farbe, Schnee & Dropouts, Film (Staub/Flecken), Regenbogen.
- **Block-Matching**: Rekonstruktion aus bewegungskompensierten Nachbarblöcken gegen Geisterbilder.
- **Automatische OSD-Erkennung** (statische, kontrastreiche Blöcke) plus manuelle Ränder.
- **Räumlicher Staub-Filter** zusätzlich zur temporären Reparatur.
- **Standbild-Modus**: PNG/JPG laden und chromatische Streifen räumlich korrigieren.
- **Viewer**: vertikaler/horizontaler Split, Zoom, Blinkvergleich, Vollbild, Frame-Schritt.
- **Export-Optionen**: VP9/VP8, vier Qualitätsstufen, Opus-Bitrate, horizontales Spiegeln,
  Crop auf 16:9 / 4:3 / 1:1 / 2.39:1, Frame-Schritt 1–4.
- **Presets** (13 mitgeliefert + eigene, lokal gespeichert), helles/dunkles Design.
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
- **HiRes-Absturz behoben**: Der Encoder bekommt Backpressure (max. 4 Frames in der Queue) und
  einen 60-s-Timeout. 3×/4× friert die App dadurch nicht mehr ein; bei einem echten Encoder-Problem
  erscheint eine klare Meldung statt einer hängenden Oberfläche.
- **AVI-Ton-Bug behoben**: 8-kHz-PCM wurde vorher als 48 kHz interpretiert und lief 6× zu schnell.
  Jetzt wird sauber auf 48 kHz resampelt (lineare Interpolation), Opus-Dauer stimmt mit dem Bild überein.
- **Mehrkanal-PCM korrigiert**: Bei Stereo wurde die Samplezahl zuvor anhand der Kanalzahl verdoppelt.
  Mono und Stereo erhalten jetzt die korrekte Audiolänge.
- **VP9-Level & Bitrate**: werden aus der Ausgabeauflösung berechnet (Level 1.0–6.0), Bitrate auf
  30 Mbit/s begrenzt; nicht unterstützte Kombinationen fallen automatisch auf VP8 zurück.
- **Frame-Schritt**: Zeitstempel wachsen jetzt mit dem Schritt, sonst wäre ein Export mit
  Schritt 2/4 doppelt bzw. viermal so schnell abgespielt worden.
- **Superres-Zeitbezug korrigiert**: Im Export lag der Fusions-Mittelpunkt versehentlich
  `radius` Frames in der Vergangenheit (bei AUTO 5 Frames). Jetzt werden nur die drei
  zeitlich korrekten, bereits bereinigten Frames (F-2, F-1, F) fusioniert; im Viewer sind
  Vor-/Nachbarfenster exakt um i-1 bzw. i+1 zentriert. Keine Geisterbilder durch alte Frames.
- **Live-Vorschau**: Änderungen an Klarheit, Schärfe, Sättigung, Weißabgleich, Autokontrast,
  Modus und Upscale-Stufe zeichnen den Viewer sofort neu (entprellt). Vorher passierte bei
  diesen Reglern sichtbar nichts, bis man erneut analysierte.
- **FPS sauber getrennt**: Quell-FPS werden für Framepositionen und Zeitstempel verwendet;
  eine manuelle FPS-Auswahl beeinflusst nur das Ausgabe-Raster. Ein 25-fps-Export aus einer
  30-fps-Quelle liest damit weiterhin die Frames zum richtigen Zeitpunkt.
- **Dateiwechsel abgesichert**: Ein verspäteter AVI-Scan oder Bild-Decode darf nicht mehr die
  anschließend ausgewählte Datei überschreiben. Entfernen einer Datei während der Verarbeitung
  ist blockiert; gelöschte Export-Ergebnisse geben ihre Blob-URL frei.
- **Splitvergleich synchronisiert**: Bei schnellem Scrubben konnten verspätete Bild-Decodes
  zuvor eine Seite mit einem älteren Frame überschreiben. Vorschauen laden jetzt separat und
  übernehmen Original und bereinigtes Bild gemeinsam; nur die jüngste Anforderung darf zeichnen.
  Auch Analyse/Export decodieren in einen privaten Puffer, damit im Viewer niemals ein Rohframe
  aus dem Export neben einem anderen bereinigten Frame stehen bleibt.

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
