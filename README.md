# Unleashed2: Vorlagen für das Wikinger-Spiel

Hier liegen die großen Ausgangsdateien (Vorlagen) für das Spiel in
[almaz6380/Unleashed-Kingdom](https://github.com/almaz6380/Unleashed-Kingdom), Ordner `vikings/`.
Sie sind zu groß für die Spielseite (GitHub Pages erlaubt höchstens 1 GB) und liegen deshalb getrennt vom Spiel.
Das Spiel selbst braucht diese Dateien nicht. Aus ihnen werden die Spiel-Fassungen gebaut.

- `vorlagen/`: alle 3D-Modelle aus Tripo (Originale oder gepackte Master mit allen Dreiecken), die ZIPs für Mixamo
  und die Mixamo-Bewegungen. Was welche Datei ist, steht in `vorlagen/LIESMICH.md`.
- Die Spiel-Fassungen baut `vikings/werkzeug/figur-stufen.mjs` im Spiel-Repository, zum Beispiel
  `node figur-stufen.mjs vorlagen/axtkaempfer-original.glb <zielordner> axtkaempfer`.

Verschoben am 29.11.2026, weil der Ordner `vikings/eingang/` im Spiel-Repository 711 MB groß geworden war.
