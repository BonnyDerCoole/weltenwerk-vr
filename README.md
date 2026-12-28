# Vier Welten – WebXR-Spielesammlung

Vier kleine Spiele in einer App, für **Meta Quest 3** (WebXR) und **Desktop** (Maus + Tastatur):

| Welt | Idee |
| --- | --- |
| **Zauberraum** | Pinch-Greifen mit Physik, Handzauber, fünf lernbare Zeichen, Radialmenü, sieben Kräfte (Stoß, Zug, Schweben, Schleudern, Handzauberpistole, Schild, Zeitlupe), fünf Ziel-Wellen mit Wanderziel, zerbrechlichem Ziel und großem Ziel. |
| **Planke** | Aufzug, Knopf, Türen, hohe Stadt, Wolken, Wind, Wackeln, Fall, Schrei, Neustart, Sitz-/Stehhöhe, Kalibrierung der Planke. |
| **Eisenmann** | Eigene Rüstung, Flug, Repulsor, Schulterraketen, Leben/Energie/Schild, Drohnen, Schwärmer, Panzer, Läufer, Zivilisten, Ringen, Credits, acht Upgrades, Gegner-Wellen mit Auszahlung. |
| **Allmacht** | Begehbare Stadt, zehn Leute mit Namen und Wünschen, Spenden mit sichtbaren Bauten (Brunnen, Bänke, Bäume, Fest), Freude, Musikbett und Stimmengewirr, Gotteskräfte und Aufträge. |

Alles läuft **lokal**: keine CDN-Links, keine Netz-Anfragen zur Laufzeit. Die App ist eine **PWA** (Manifest + Service Worker) und speichert den Spielstand im LocalStorage (JSON-Export/Import). Sprachen: **Deutsch / Englisch**.

**Spielbar online:** <https://bonnydercoole.github.io/weltenwerk-vr/>

## Auf der Quest 3 installieren

Die App liegt fertig gebaut auf GitHub Pages und braucht keine weitere Einrichtung:

1. Auf der **Quest 3** den **Meta Quest Browser** öffnen und `https://bonnydercoole.github.io/weltenwerk-vr/` aufrufen.
2. Im Browser-Menü **„Installieren“** bzw. **„Zum Startbildschirm hinzufügen“** antippen. (Der gleiche Hinweis steht auf der Startseite der App, auf Deutsch und Englisch.)
3. Das Icon **„Vier Welten“** landet in der Bibliothek der Brille und startet die App im eigenen Fenster (ohne Adressleiste). Im Menü dann **„In VR starten“** drücken.
4. Nach dem ersten Laden funktioniert die App auch **offline** (Service Worker). Updates kommen automatisch beim nächsten Online-Start bzw. Neuladen.

Unterwegs am Desktop oder Handy installiert man sie genauso über die Installieren-Funktion des Browsers.

### Wie die Veröffentlichung funktioniert

- Repository: <https://github.com/BonnyDerCoole/weltenwerk-vr> (öffentlich). Der Branch `main` enthält die Anleitung und den GitHub-Actions-Ablauf `.github/workflows/pages.yml`.
- Der Ablauf („Auf GitHub Pages veroeffentlichen“) lädt das geprüfte Build-Paket von `dist/` (SHA-256-geprüft), entpackt es und veröffentlicht es über GitHub Pages. GitHub Pages ist auf „GitHub Actions“ als Quelle gestellt, gebaut wird nichts auf GitHub – veröffentlicht wird genau das hier getestete `dist/`.
- Der Build nutzt **relative Pfade** (`vite.config.ts`: `base: './'`), Manifest, Icons, Service Worker und XR-Profile liegen unter `./` und funktionieren damit auch im Unterpfad `/weltenwerk-vr/`.
- Neu veröffentlichen nach einer Änderung: `npm run check`, `npm run test:e2e`, neues Paket von `dist/` ablegen, im jeweiligen Workflow die neue Paketadresse/SHA eintragen, auf `main` committen – Actions baut und veröffentlicht.

### APK / TWA-Hülle (nicht gebaut – Anleitung)

In der Bauumgebung gab es **kein Java/JDK, kein Android-SDK, kein `adb` und keinen Signaturschlüssel**. Deshalb wurde **keine APK** gebaut (auch keine Attrappe). Der Browser-Weg oben ist vollständig und braucht keine APK. Wer eine Hülle (Trusted Web Activity) möchte:

1. **Digital Asset Links** bereitstellen: TWA braucht `https://bonnydercoole.github.io/weltenwerk-vr/.well-known/assetlinks.json` mit dem SHA-256-Fingerabdruck des Signaturschlüssels und dem Paketnamen (z. B. `de.bonnydercoole.weltenwerk`). Datei in `dist/.well-known/assetlinks.json` legen und neu veröffentlichen.
2. **Bauen** (einer der beiden Wege):
   - **PWABuilder** (<https://www.pwabuilder.com>): URL `https://bonnydercoole.github.io/weltenwerk-vr/` eingeben → „Android“ → Paketname, Version, Icon prüfen → „Generate“ → signiertes Paket und `assetlinks.json` herunterladen.
   - **Android Studio** oder **Bubblewrap** (`npm i -g @bubblewrap/cli`, `bubblewrap init --manifest https://bonnydercoole.github.io/weltenwerk-vr/manifest.webmanifest`, `bubblewrap build`): erzeugt eine TWA mit `twa-manifest.json`; den Keystore (`android.keystore`) gut aufbewahren, mit ihm wird jede weitere Version signiert. In der TWA den App-Modus „Immersive“ und `https://bonnydercoole.github.io` als erlaubte Herkunft setzen.
3. **Entwicklermodus am Kopfhörer**: In der Meta-Horizon-App unter *Einstellungen → Entwickler* den Entwicklermodus einschalten (Organisation im Meta-Entwicklerkonto anlegen, Kopfhörer per USB anschließen, Verbindung am Kopfhörer bestätigen).
4. **Installieren**: `adb install weltenwerk.apk` (oder das Paket am Kopfhörer über einen Dateimanager öffnen). Beim ersten Start ggf. **„Unbekannte Quellen zulassen“** bestätigen. Alternativ die APK im Entwickler-Dashboard unter *App-Verteilung → Upload* hochladen und über einen Testkanal installieren.
5. **Nach dem ersten Start**: TWA zeigt eine Adressleiste, wenn `assetlinks.json` fehlt oder nicht zur Signatur passt – dann Schritt 1 mit dem echten Fingerabdruck (`keytool -list -v -keystore android.keystore`) wiederholen.

### Auf echter Hardware nachzujustieren

Die automatischen Tests liefen in Chromium mit Software-Rendering und im IWER-XR-Emulator, nicht auf einer Quest 3. Beim ersten Test auf der Brille gezielt prüfen:

- **Bildrate/Bildqualität**: Stufe „Automatisch“ wählt auf Quest-Browser „Mittel“; wenn es ruckelt, im Menü auf „Niedrig“ schalten, wenn es luftig bleibt, auf „Hoch“.
- **Planke**: „Planke am Boden ausrichten“ im Aufzug drücken (setzt Augenhöhe über der Planke und den Startpunkt) und mit „Sitzhöhe tiefer/höher“ (±5 cm) nachjustieren, falls die Planke zu hoch oder zu tief liegt.
- **Drehen/Bewegen**: Snap-Turn vs. Sanft und Stick vs. Teleport-Schritt im Menü wählen – je nachdem, was besser verträglich ist.
- **Handtracking**: Pinch-Zonen, offene Hand (Zauber), Handflächenstoß (Planke: nach vorn) und Zeichnen im Zauberraum mit echten Händen prüfen; ggf. Toleranzen in `src/platform/input.ts` und `src/games/magie/signs.ts` nachziehen.
- **Controller**: Trigger-/Grip-Schwellen, Stick-Neigungswinkel und Haptik; XR-Profilmodelle (Quest Touch Plus) sichtbar?
- **Lesbarkeit**: HUD-Textgröße, Kontrast der 3D-Schwebetafeln und Toasts bei Tageslicht.
- **Ton**: Lautstärke der WebAudio-Effekte, des Musikbetts und des Stimmengewirrs am Kopfhörer (Musik im Pausenmenü abschaltbar).
- **Installation**: Icon in der Bibliothek, Start ohne Adressleiste, Offline-Start im Flugmodus.

## Starten

Voraussetzungen: Node.js ≥ 20.19 (oder ≥ 22.12) und npm.

```sh
npm install
npm run dev        # http://localhost:5173 – mit IWSDK-Entwicklungsmodus
# oder
npm run build
npm run preview    # gebaute App (HTTPS über das IWSDK-Plugin, Port 4173)
npm run serve      # gebaute App über einfaches HTTP (Port 3000, z. B. für PWA-Tests)
```

Für Quest 3: den Rechner per HTTPS oder als PWA erreichbar machen, die Seite im **Meta Quest Browser** öffnen und **„In VR starten“** drücken. Am Desktop zeigt `?spiel=magie` (oder `planke`, `eisenmann`, `allmacht`) ein Spiel direkt.

## Grafikstufen und Komfort

- **Grafikstufen**: „Automatisch“, „Hoch“, „Mittel“, „Niedrig“ – Umschalter im Menü (`Grafik: …`). „Automatisch“ wählt anhand von Gerät/GPU: Desktop/Emulator = Hoch, Quest-Browser oder starke Handy-GPU = Mittel, Handy = Niedrig. Die Stufe wirkt auf Pixelverhältnis, Schatten(karte), Partikelmenge, Wolken, Regen, Autos, Sterne und Zusatzdetails (Leuchtbänder, Markierungen, Laternen) und wird im LocalStorage gemerkt.
  - Werte: **Hoch** Pixelratio 2, Schatten an (1024), volle Partikel/Wolken/Autos; **Mittel** 1,25, Schatten aus, 60–65 %; **Niedrig** 1, Schatten aus, 30–40 %, keine Leuchtbänder, keine Querstraßen-Markierungen und keine Laternenköpfe.
  - Schatten sind derzeit nur **vorbereitet** (Renderer-Schattenkarte an/aus, Kartengröße, Typ) – die Lichter in den Szenen werfen noch keine Schatten, deshalb ändern die Stufen Bilder, aber keine Schattenkanten.
- **Komfort (VR)**: Im Menü umschaltbar, ebenfalls gespeichert:
  - **Drehen**: „Ruckartig (Snap)“ (30°-Schritte mit Hysterese) oder „Sanft“ (rechter Stick, kontinuierlich).
  - **Bewegen**: „Stick“ (linker Stick, kontinuierlich) oder „Teleport-Schritt“ (ein Stickstoß = ein Schritt: 0,55 m Planke, 2,4 m Allmacht, 4,5 m Eisenmann).
- **Planke-Kalibrierung**: Im Aufzug (und als HUD-Knopf „Ausrichten“) gibt es **„Planke am Boden ausrichten“** (`C`): setzt in VR die Augenhöhe über der Planke und den Startpunkt auf den Plankenanfang; am Desktop neigt die Kamera danach etwas nach unten. Dazu **Sitzhöhe tiefer/höher** (`[` / `]`, ±5 cm, max. ±30 cm), das nur in der Sitzhöhe wirkt.
- **Leistung**: Instancing für Stadtblöcke, Gebäude, Dächer, Leuchtbänder, Straßenmarkierungen, Laternen, Autos, Wolken (je ein `InstancedMesh`), Partikel kommen aus einem Pool mit wiederverwendeten Vektoren, keine `new`-Vektoren im Frame-Loop der Bewegungslogik; Texturen sind kleine Canvas-Texturen. Autos in der Planke: 20 statt 46, Wolken 10 statt 12 Gruppen (40 Puffs in 1 Draw Call statt ~46), Regen 320 statt 700 Punkte, Allmacht-Partikelpool 96 statt 180 und Planke-Pool 120 statt 180.

## Steuerung (Desktop)

- **Maus:** Menü, Knöpfe, Zeichenfläche; Klick ins Bild wirkt als Zauber bzw. Schuss.
- **Pause:** `P` (oder `Esc` in der Pause) öffnet/schließt das Pausenmenü mit Grafikstufe, Drehen, Ton, Musik, „Hinweis erneut zeigen“, „Weiter“ und „Zurück zum Menü“. In VR: linken Grip drücken oder die linke Handfläche 0,9 s nach oben halten.
- **Esc:** schließt ein Fenster; in der Pause beendet es zuerst die Pause; ohne Fenster zurück ins Menü.
- **Zauberraum:** `F` greifen/ablegen, `Leertaste` Zauber, `Q` Radialmenü, `M` Zeichenbuch, `1–7` Zauber, `R` Runde neu.
- **Planke:** `W/S` bzw. `A/D` gehen, `Leertaste` Aufzug/Start/Schritt, `S` Schrei, `T` Sitz/Steh, `C` Planke ausrichten, `[`/`]` Sitzhöhe ±5 cm, `R` Neustart.
- **Eisenmann:** `W/A/S/D` fliegen, `Leertaste`/`Shift` Boost, `Q/E` drehen, `F` Repulsor, `R` Rakete, `U` Rüstungsmenü (`1–8` kauft), `Esc` schließen.
- **Allmacht:** `W/A/S/D` gehen, `E` Spende, `F` Wunsch, `H` heilen, `R` Wetter, `T` Zeit, `B` schweben, `G` riesig, `V` fliegen, `X` Segen, `K` Kräfte-Übersicht.

In VR: Handtracking (Pinch, offene Hand, Handflächen) oder Controller; beide Griffe gleichzeitig schalten im Allmacht-Spiel die Zeitlupe. Die HUD-Knöpfe sind in VR als schwebende 3D-Panels an der Hand bzw. vor der Kamera.

**Handtracking-Verhalten**: Pinch hat eine 90-ms-Grace-Zeit und Hysterese (löst nicht bei jedem Zittern), offene Hand und Handflächen haben getrennte Ein-/Ausschwellen. Die Zeichenerkennung glättet die Spur (2 Durchgänge), tippt sie auf 64 Punkte ab, sucht Startpunkt-Versatz und Drehung (±30°) und nutzt eine Toleranz je Zeichen; ein Kreis darf an beliebiger Stelle beginnen.

## Runde 4: Wellen, Gegner, lebendige Stadt

- **Zauberraum – Ziel-Wellen**: 5 Wellen mit klarer Ansage als 3D-Banner, im HUD und als Toast („Welle 2 von 5“), dazwischen eine kurze Verschnaufpause mit Auszahlung (Credits + Punkte, Wellen-Ergebnis; alle 5 Wellen zusammen +150 Punkte und +60 Credits). Jede Welle hat 4 Ziele: ein **Wanderziel** (gleitet seitlich), ein **zerbrechliches Ziel** (ein Treffer, zersplittert mit Partikeln), eine Scheibe und ein **großes Ziel** mit 4 Treffern, das alle ~5 s einen orangen Bolzen wirft und bei einem Treffer die Combo zurücksetzt. Das HUD zeigt Punkte, Combo, Welle, Bestwert und Treffer; das große Ziel trägt ein Trefferpunkte-Schild. Regeln in `src/games/magie/waves.ts`.
- **Eisenmann – Gegner und Wellen**: Zwei neue Gegner: **Schwärmer** (klein, wendig, Sturzflug auf den Helden, 7 Schaden, 20 Credits) und **Läufer** (schwer, stapft am Boden, schießt aus der Ferne, 13 Schaden, 45 Credits). Wellen mit steigender Zahl (Welle 1: 3 Drohnen, 2 Schwärmer, 1 Läufer; bis zu 5 Drohnen, 4 Schwärmer, 2 Panzer, 2 Läufer), klarer Ansage („Welle 1: 6 Gegner“), Wellen-Ende mit Auszahlung (40 + 15 je Welle) und 3 s Verschnaufpause; kein Nachschub innerhalb der Welle. Dazu: **Schildanzeige** mit goldenem Lade-Ring, **Trefferblitz am Bildrand** (rot, bei Schildtreffer blau), Explosionen mit Partikeln und **Trümmerteilen**, die kurz weiterfliegen. Regeln in `src/games/eisenmann/waves.ts`.
- **Allmacht – Stadt beleben**: Prozedurales **Musikbett** (4 wechselnde Akkorde im 2,6-s-Takt) und **Stimmengewirr** (gefilterte Rauschfetzen in wechselnder Tonlage) aus WebAudio, Pegel 0,055 bzw. 0,04 (Spieleffekte liegen bei 0,1–0,42), im Pausenmenü mit „Musik: An/Aus“ abschaltbar (`settings.music`). **Spenden-Bauten**: ab 3 Spenden erscheint ein Brunnen auf dem Platz, ab 5 Bänke und Bäume, ab 8 ein kleines Fest mit drei Buden und zwei Lichterketten (12 Lampen) – sofort sichtbar, aus `god.donations` abgeleitet und damit im Spielstand. **Passanten** winken mit den Armen, drehen sich zu dir, und wer in der Nähe (7,5 m) beschenkt wird oder steht, sagt eine kurze Dankeszeile als Sprechblase. Regeln in `src/games/allmacht/logic.ts`.
- **Bewusst einfacher umgesetzt** (ehrlich): „große Spende“ heißt 3, 5 und 8 Spenden (kein eigener Spendenbetrag); das Stimmengewirr sind gefilterte Rauschfetzen, keine echten Stimmen oder Aufnahmen; das Fest besteht aus drei Buden und Lichterketten, ohne Karussell; das große Ziel wehrt sich nur mit einem Bolzen, der die Combo zurücksetzt (kein Schaden); im Zauberraum gibt es genau ein großes Ziel pro Welle; die Eisenmann-Wellen laufen endlos weiter (Gegnerzahl wächst bis zur Pool-Grenze).
- **Prüfung**: 81 Unit-Tests in 7 Dateien (neu `tests/unit/round4.test.ts`), 121 E2E-Prüfungen (0 Fehler, 0 Warnungen, 0 Fremdanfragen), 33 Screenshots aus dem E2E-Lauf; neu veröffentlicht und auf der Live-Adresse geprüft (13/13 Live-Prüfungen: neuer Build, Pause mit Musik, Offline-Neuladen, 0 Fehler/Warnungen).

## Runde 3: erster Eindruck, Führung, Pause

- **Erste Einblendung je Spiel**: Beim ersten Start eines Spiels erscheint ein ruhiger Text in der 3D-Welt (kein HTML) mit drei Zeilen dazu, was die Hände tun. Gesehen wird pro Spiel in `settings.introSeen` gemerkt; im Menü setzt **„💡 Hinweise zurücksetzen“** das zurück, in der Pause zeigt **„Hinweis erneut zeigen“** den Text noch einmal. Bei der Planke erscheint die Einblendung erst, wenn die Aufzugstüren offen sind (nicht hinter dem Aufzugsdialog).
- **Schwebendes Ziel am Start**: Jedes Spiel hat ein Leuchtfeuer mit Text und hüpfendem Kegel (Zauberraum: nächstes Ziel, Planke: Aufzug/Planke, Eisenmann: erste Drohne, Allmacht: Lina). Es verschwindet nach der ersten Handlung.
- **Pausenmenü** (Desktop `P`, VR linke Handfläche 0,9 s oder linker Grip): Grafikstufe, Drehen, Ton, Hinweis erneut, Weiter, Zurück zum Menü; die Spielzeit steht in der Pause still. Mit Handtracking über die 3D-HUD-Knöpfe erreichbar. (In Runde 4 kam „Musik: An/Aus“ als siebter Punkt dazu.)
- **Zauberraum**: Hand-Zaubierpistole mit 6-Schuss-Magazin, automatischem Nachladen und Streuschuss (3 Strahlen), Munitionsanzeige im HUD, Leuchtspur an der rechten XR-Hand, Combo-Bonus als reine Regel (`hitPoints`), Zeichen-Fortschritt „Zeichen gelernt: n von 5“ im HUD.
- **Planke**: Hubschrauber und fünf Vögel über der Stadt, Wind je Höhe (`windLevel`), Knarzen und Wackeln der Planke bei jedem Schritt (`plankWobble`), klare Zeile „Da geht’s raus → Aufzug starten“ am Aufzug, weicher Aufprall mit Partikelwolke und Meldung „Weich gelandet – nochmal!“.
- **Eisenmann**: zwei neue Upgrades (Schussrate ×1,2 je Stufe, Streuschuss mit 3 Strahlen) → 8 Upgrades im Laden; Neigen in die Kurve (Roll), Speed-Linien beim Boost, Leuchtfeuer zur ersten Drohne.
- **Allmacht**: 12 Aufträge plus freies Spiel (mindestens 10 verschiedene Arten, u. a. Heilen, Retten, Segen, Spenden, Wünsche, Regen), 10 Autos auf einer Ringstraße und 10 flanierende Passanten (je ein `InstancedMesh`), Tag/Nacht-Zyklus (150 s) mit Sonnenstand und Lichtfarbe, Kräfte-Übersicht mit Symbol, Name, Erklärung und Sperrstatus (`K` oder HUD-Knopf „Kräfte“).
- **Bewusst nicht oder einfacher umgesetzt** (ehrlich): im Zauberraum keine neuen Wellen/zusätzlichen zerbrechlichen Ziele; bei Eisenmann keine neuen Gegnerarten oder Wellen (nur die zwei Upgrades, Neigen, Speed-Linien, Leuchtfeuer); bei Allmacht keine Sprachaufnahmen/Stimmengewirr und kein Musikbett, keine neuen Bänke/Fest-Bauten bei Spenden (Spende bleibt: Freude, Herzen, Ansehen, Auftrag). Diese Punkte wurden in Runde 4 nachgeholt.

## Prüfen

```sh
npm run typecheck  # TypeScript
npm run test       # Unit-Tests (Vitest): Zeichen (+ Rausch-Simulationen), Zauber, Planke, Upgrades, Treffer, Spenden/Aufträge, Grafikstufen & Komfort
npm run build      # Produktionsbuild nach dist/
npm run test:e2e   # Browser-Durchlauf mit Playwright (nach npm run build); legt screenshots/ an
node scripts/live-check.mjs  # prüft die Live-Adresse (neuer Build, Pause, Offline) und legt Live-Screenshots ab
```

`npm run test:e2e` startet einen kleinen HTTP-Server für `dist/` auf `127.0.0.1:4180` (oder nutzt `E2E_URL`). Mit `E2E_SUBPATH=1 npm run test:e2e` liefert er den Build unter `/weltenwerk-vr/` aus (wie GitHub Pages). Hinweis: In Umgebungen ohne System-Bibliotheken für Chromium hilft `node scripts/get-browser-libs.mjs` (lädt die nötigen Ubuntu-Bibliotheken ohne root nach `/tmp/pw-root`, siehe Skriptkopf). Auf einem normalen Rechner genügt `npx playwright install chromium`.

**Stand Runde 4**: 81 Unit-Tests in 7 Dateien grün, 121 E2E-Prüfungen grün (0 Konsolenfehler, 0 Warnungen, 0 Seitenfehler, 0 fehlgeschlagene Anfragen, 0 Fremdanfragen), 33 Screenshots aus dem E2E-Lauf; auf der Live-Adresse zusätzlich geprüft: Start mit neuem Build, Service Worker, Zauberraum-Welle 1 von 5, Pausenmenü mit 7 Punkten inkl. Musik, Offline-Neuladen (4 Weltkarten), 0 Fehler/Warnungen (13/13).

### Leistungsmessung im E2E-Lauf

Der E2E-Lauf misst alle ~0,6 s `renderer.info` und die Frame-Rate und legt die Werte in `screenshots/performance.json` ab. **Wichtig:** Das ist Headless-Chromium mit **SwiftShader** (Software-Rendering, kein GPU-Treiber) auf einem kleinen Fenster – die Bildrate (1–2 fps) ist **kein** Quest-3-Messwert und sagt nichts über 72 fps auf der Brille aus. Belastbar sind Draw Calls, Dreiecke und Texturen sowie die **relativen Unterschiede** zwischen den Grafikstufen. Beispielwerte aus dem letzten Lauf (kleine Abweichungen je Lauf sind normal):

| Szene | fps* | Draw Calls | Dreiecke | Punkte | Texturen |
| --- | --- | --- | --- | --- | --- |
| Menü (Hoch) | 2 | 108 | 28.890 | 380 | 18 |
| Menü (Niedrig) | 2 | 108 | 28.890 | 160 | 18 |
| Zauberraum (Hoch) | 1 | 254 | 12.822 | 0 | 37 |
| Planke (Hoch) | 1 | 67 | 23.702 | 0 | 43 |
| Allmacht (Hoch, Regen) | 3 | 324 | 25.658 | 320 | 70 |
| XR-Emulator: Allmacht | 2 | 781 | 77.025 | 0 | 76 |

\* Software-Rendering, nur als Anhaltspunkt. XR rendert beide Augen (daher mehr Calls/Dreiecke). Auf echten 72 fps auf der Quest 3 muss noch auf dem Gerät gemessen werden (siehe „Auf echter Hardware nachzujustieren“).

## Runde-4-Screenshots

Belege aus dem E2E-Lauf (Software-Rendering, kleine Fenster):

- `32-zauberraum-welle.png` – Welle 1 von 5 mit Ansage und den neuen Zielarten
- `33-allmacht-brunnen.png` – Brunnen nach der dritten Spende
- `34-allmacht-fest.png` – Bänke, Bäume und Fest mit Lichterkette nach acht Spenden
- `35-eisenmann-schwaermer.png` – Schwärmer-Treffer mit Trefferblitz
- `36-eisenmann-welle.png` – Eisenmann: Wellen-HUD (Welle 1, 6 Gegner) mit der Start-Einblendung

## Aufbau

```
src/platform/   App, Menü, Eingaben (Tastatur, Maus, XR), HUD, Speicher, Ton, i18n, PWA, Emulator, Grafikstufen (quality.ts), Komfort (comfort.ts)
src/games/      magie/ · planke/ · eisenmann/ · allmacht/ (je Spiel + reine Logikdateien)
public/         Manifest, Service Worker, Icons, XR-Profile, leere IWSDK-Szene
tests/unit/     Unit-Tests der reinen Logik (inkl. signs-noise für verrauschte Handspuren, platform für Stufen/Komfort, round4 für Wellen/Gegner/Bauten/Musik)
scripts/        Icons erzeugen, Browser-Hilfsbibliotheken, E2E-Durchlauf, Live-Prüfung (live-check.mjs), dist-Server
docs/           Architektur, Ordner, Technik, Plan, UI, MVP
screenshots/    Belege aus dem automatischen Browser-Durchlauf (inkl. performance.json, 24-live-github-pages.png; neu in Runde 4: 32-zauberraum-welle, 33-allmacht-brunnen, 34-allmacht-fest, 35-eisenmann-schwaermer, 36-eisenmann-welle)
```

Mehr dazu: [Architektur](docs/01_ARCHITEKTUR.md) · [Ordnerstruktur](docs/02_ORDNERSTRUKTUR.md) · [Technologiewahl](docs/03_TECHNOLOGIEWAHL.md) · [Entwicklungsplan](docs/04_ENTWICKLUNGSPLAN.md) · [UI-Konzept](docs/05_UI_KONZEPT.md) · [MVP-Umfang](docs/06_MVP_UMFANG.md) · [Modding](MODDING.md) · [Lizenzen](assets/LIZENZEN.md)

## Grenzen

- **Echte Quest-3-Hardware** wurde hier nicht geprüft. XR wurde im mitgelieferten IWER-Emulator (Meta Quest 3) gestartet; Handtracking-Gesten, Komfort, Kalibrierung und Leistung (72 fps) auf dem Gerät sind offen.
- Das 3D-HUD hat Platz für **acht** Knöpfe. Im Allmacht-Spiel fehlt dort „Zeit“; in VR gibt es dafür beide Griffe gleichzeitig, am Desktop die Taste `T`.
- Die Schatten sind nur vorbereitet (siehe „Grafikstufen“); Licht-Schatten werfen die Szenen noch nicht.
- Grafik, Töne und Figuren sind **prozedural** (Three.js + WebAudio), nicht von Hand modelliert oder aufgenommen.
- Die Browser-Tests liefen mit Software-Rendering (SwiftShader) auf einem kleinen Bildschirm. Die Screenshots in `screenshots/` zeigen dieses Bild, nicht die Optik auf Quest 3.
