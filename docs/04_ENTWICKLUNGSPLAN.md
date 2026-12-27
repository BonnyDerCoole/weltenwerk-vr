# 04 Entwicklungsplan

## Erledigt

1. **Grundgerüst** – Vite + IWSDK 1.3.0, `World.create`, eigenes Schleifensystem `AppLoopSystem`, XR-Ein-/Ausstieg, IWER-Emulator, PWA (Manifest, Service Worker, Icons).
2. **Plattform** – `BaseGame`/`GameEnv`, `InputHub` (Tastatur, Maus, XR), 3D-Menü mit vier Portalen, DOM-HUD + Toasts, `Panel3D`-Knöpfe, Store mit LocalStorage und JSON-Export/Import, WebAudio-Töne, DE/EN-Texte.
3. **Zauberraum** – Havok-Physik, Pinch-Greifen, Handzauber-Pistole, fünf Zeichen mit Erkennung, Zeichenbuch, Radialmenü, sieben Kräfte, Übungslevel (3 Schritte) und freies Spiel.
4. **Planke** – Aufzug mit Knopf und Türen, hohe Stadt (Autos, Wolken, Wind), Wackeln, Zielzone, Fall mit Kamera und Schrei, Bestzeit, Sitz-/Stehhöhe mit Warnung, Neustart.
5. **Eisenmann** – Flug, Repulsor, Schulterraketen, Leben/Energie/Schild, Drohnen/Panzer/Zivilisten/Ringe, zyklische Aufträge, Credits, sechs Upgrades mit Stufen.
6. **Allmacht** – begehbare Stadt, zehn benannte Leute mit Wünschen und Freude, Spenden, Wünsche, acht Kräfte mit Freischaltung, Auftragskette.
7. **Prüfung** – Unit-Tests (34 Tests in 3 Dateien), Browser-Durchlauf (62 Prüfungen: Menü, vier Spiele mit Eingabeschritt und Zustandsänderung, XR-Start im Emulator, Offline-Neuladen, Fehlerbilanz), Screenshots in `screenshots/`.
8. **Dokumente** – README, sechs Docs, MODDING, LIZENZEN.
9. **Runde 2: Feinschliff, Leistung, Veröffentlichung**
   - **Konsole sauber**: `map: undefined` entfernt, `renderer.setSize` während XR-Sitzungen übersprungen und beim Verlassen nachgeholt → 0 Fehler, 0 Warnungen im E2E.
   - **Leistung**: Instancing (Stadtblöcke, Gebäude, Dächer, Leuchtbänder, Straßenmarkierungen, Laternen, Autos, Wolken), Wolken 10 statt 12 Gruppen, Autos 20 statt 46, Regen 320 statt 700, kleinere Partikelpools, keine Vektor-Allokationen im Frame-Loop der Bewegung; Grafikstufen „Hoch/Mittel/Niedrig/Auto“ (`quality.ts`) mit Geräte-Vorauswahl, umschaltbar im Menü, gespeichert.
   - **Handtracking**: Pinch mit 90-ms-Grace und Hysterese, größere Handflächenzonen mit Hysterese, Zeichenerkennung mit Glättung, Resampling (64 Punkte), Startpunkt-Versatz, Drehung ±30°, Toleranz je Zeichen; Unit-Tests mit verrauschten Spuren (`tests/unit/signs-noise.test.ts`).
   - **Komfort**: Snap-Turn/Sanft (`TurnController`), Stick/Teleport-Schritt (`PulseTrigger`) in Allmacht, Eisenmann und Planke; Planke: „Planke am Boden ausrichten“ (`C`), Sitzhöhen-Korrektur ±5 cm (`[`/`]`).
   - **Veröffentlichung**: GitHub Pages unter <https://bonnydercoole.github.io/weltenwerk-vr/> (Repo `BonnyDerCoole/weltenwerk-vr`, Actions veröffentlichen das SHA-256-geprüfte `dist/`-Paket), Installationshinweis auf der Startseite DE/EN, Offline-Neuladen unter dem Unterpfad geprüft. APK/TWA nicht gebaut (kein Java/Android-SDK/Keystore in der Bauumgebung) – Anleitung im README.
   - **Prüfung**: 53 Unit-Tests in 5 Dateien, 78 E2E-Prüfungen (0 Fehler, 0 Warnungen), 24 Screenshots, Leistungsmessung in `screenshots/performance.json` (SwiftShader-Anhaltspunkt).

## Bewusst später

- Feinschliff auf echter Quest-3-Hardware (Handtracking-Gesten, Komfort, Bildrate, Kontrast).
- Mehrstufige Level, Musik, Sprachausgabe, Bestenlisten.
- Weitere Sprachen; bisher DE/EN.
- Echte 3D-Modelle statt prozeduraler Figuren.

## Nächste Schritte (Vorschlag)

1. Auf Quest 3 installieren (Link im Quest Browser öffnen, Installieren antippen) und auf echter Hardware nachjustieren: Bildrate (72 fps), Handtracking-Gesten (Pinch, offene Hand, beide Griffe), Planken-Kalibrierung, Lesbarkeit, Ton. Liste im README.
2. Auf der Brille messen, ob Stufe „Mittel“ (automatisch) 72 fps hält; sonst „Niedrig“ als Vorgabe für Quest setzen oder Details weiter ausdünnen (LOD für Gegner/Gebäude).
3. Schatten wirklich aktivieren (Licht-Schatten in den Szenen) oder Schattenoption aus der Stufe entfernen.
4. Optional: APK/TWA bauen (PWABuilder oder Android Studio, Anleitung im README) inkl. `.well-known/assetlinks.json`.
5. Weitere Upgrades/Aufträge und kleine Tutorial-Hinweise in XR; Content-Packs über `MODDING.md`.
