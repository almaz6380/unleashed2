# Eingang (Vikings): Ausgangsdateien des Users

Hier liegen die Vorlagen, aus denen die Figuren des Wikinger-Spiels entstehen. Alles wird aufgehoben.
Die Fassungen fürs Spiel entstehen daraus mit `../werkzeug/figur-stufen.mjs` (schauen nach +z, stehen auf y = 0).

## Anführer
- `anfuehrer-master.glb` (19 MB): **1 Mio. Dreiecke**, Texturen unverändert in 4K (Farbe, Normal, Rauheit/Metall),
  Meshopt-gepackt, ohne Skelett. Gebaut am 27.11.2026 aus dem Tripo-Export des Users: 4,95 Mio. Dreiecke, 153 MB,
  ohne Retopo. **Das Original ist zu groß für GitHub (Grenze 100 MB) und liegt nur im Google Drive des Users.** Für
  alle Fassungen bis 600.000 Dreiecke reicht diese Datei als Quelle. Die Figur ist 1 Einheit hoch, steht auf y = 0
  und schaut nach +z.
- `anfuehrer-fuer-mixamo.zip` (1,5 MB): grobe Hilfsfigur für Mixamo, 24.000 Dreiecke, als OBJ mit Farb-Textur,
  185 cm. Gebaut mit `../werkzeug/figur-stufen.mjs` und `../../werkzeug/obj-fuer-mixamo.mjs`. Sie ist im Spiel nie zu
  sehen: Mixamo setzt das Skelett ein, die Gewichte werden danach auf die feine Figur übertragen.
- `mixamo/anfuehrer/`: die sechs Bewegungen aus Mixamo als FBX: `breathing-idle.fbx` (mit Figur und Skelett, „With
  Skin“), `running`, `attack-downward`, `attack-horizontal`, `battlecry`, `walking-to-dying` (alle „Without Skin“).

## Axtkämpfer
- `axtkaempfer-original.glb` (17 MB): **das Original aus Tripo, unverändert** (28.11.2026, aus der Tripo-App am
  Handy): 1,96 Mio. Dreiecke, Farbe/ORM/Normal in 4K, mit gltfpack gepackt (Meshopt), ohne Skelett. Die Figur schaut
  hier nach +x und hat die Mitte im Ursprung; `figur-stufen.mjs` dreht sie nach vorn und stellt sie auf den Boden.
- `axtkaempfer-fuer-mixamo.zip` (0,9 MB): Hilfsfigur für Mixamo, 24.000 Dreiecke, 180 cm.
- **21.12.2026, über den Tripo-Konnektor erzeugt** (je etwa 2 Mio. Dreiecke, 12 MB, Bilder 2048, ohne PBR, 40 Credits je
  Modell). Daraus jeweils `vikings/modelle/dorf/<name>-s2|s3.glb` (30.000 Flächen):
  - `holzfaellerlager-stufe3-original.glb` (S.4): Werkstatt mit Kran, Holzstapel, Karren. Im Spiel kleiner (9 m).
  - `eisenmine-stufe3-original.glb` (S.9): Förderturm mit Leiter auf Felshügel, zwei Stollen, Lagerhaus. 270°.
  - `schmiede-stufe3-original.glb` (S.13): Steinhaus mit hohem Schornstein, Ambosse, Schilde. 270°.
  - `trainingsplatz-stufe3-original.glb` (S.15): großer Platz mit Zaun, Puppen, Hütte; sehr flach.
  - `kaserne-stufe2-original.glb` (S.21): langes Haus, Waffengestelle, Schilde. 270°.
  - `kaserne-stufe3-original.glb` (S.22, zweiter Versuch ohne Turm): lange Halle, Vordach mit Schilden, rote Banner. 180°.
  - `methalle-stufe2-original.glb` (S.23, zweiter Versuch): lange, niedrige Festhalle mit Bänken. 270°.
  - `methalle-stufe3-original.glb` (S.24, zweiter Versuch): sehr lange Königshalle, Schilde, rote Banner. 270°.
  - `werft-stufe2-original.glb` (S.25): Bootsrumpf unter einem Dach, Kran.
  - `werft-stufe3-original.glb` (S.26): Langschiff mit rot-weißem Segel, Werkstatt. Im Spiel 12,6 m lang (Platz bleibt).
  - `brunnen-original.glb` (D.1, Schmuck): noch nicht im Spiel.
  - `kaserne-stufe3-alt-`, `methalle-stufe2-alt-`, `methalle-stufe3-alt-original.glb`: erste, verworfene Versuche
    (Kaserne mit Pagoden-Turm, Methallen zu klein).
- `mixamo/axtkaempfer/` (kommt noch): Breathing Idle („With Skin“), Running (In Place), Standing Melee Attack
  Downward, Standing Melee Attack Horizontal, Walking To Dying (alle „Without Skin“).

## Bogenschützin
- `bogenschuetzin-original.glb` (19 MB): **das Original aus Tripo, unverändert** (28.11.2026, Tripo-App, direkt im
  Chat geschickt): 1,93 Mio. Dreiecke, Farbe/ORM/Normal in 4K, gltfpack/Meshopt, ohne Skelett, schaut nach +x.
  Köcher mit Pfeilen auf dem Rücken und Zopf über der Schulter sind Teil der Figur.
- `bogenschuetzin-fuer-mixamo.zip` (1,1 MB): Hilfsfigur für Mixamo, 24.000 Dreiecke, 170 cm.
- `mixamo/bogenschuetzin/` (kommt noch): Breathing Idle („With Skin“), Running (In Place), ein Bogenschuss (Suche
  „arrow“, Ausholen und Schuss in einer Bewegung), Walking To Dying (alle „Without Skin“).

## Schildträger
- `schildtraeger-master.glb` (15 MB): **alle 1,95 Mio. Dreiecke, gepackt** (Meshopt, fein gerastert), Texturen
  unverändert. Gebaut am 28.11.2026 aus dem Export des Users per Drive-Link: 61 MB, ungepackt, von der Tripo-Web-Seite
  (Erzeuger „Tripo“), **Texturen nur 2048 Pixel** (alle anderen Figuren haben 4096). Das Original liegt nur in seinem
  Drive. Der Master schaut nach +z, steht auf y = 0, doppelte Punkte an harten Kanten sind zusammengelegt.
- `schildtraeger-fuer-mixamo.zip` (1,6 MB): Hilfsfigur für Mixamo, 24.000 Dreiecke, 185 cm.
- `mixamo/schildtraeger/` (kommt noch): wie beim Axtkämpfer.

## Axt des Anführers (Waffe 1.5)
- `axt-anfuehrer-original.glb` (22 MB): **das Original aus Tripo, unverändert** (29.11.2026, direkt im Chat):
  1,93 Mio. Dreiecke, Farbe/ORM/Normal in 4K, gltfpack/Meshopt. Steht senkrecht, Klinge nach −x. Die Spiel-Fassungen
  (`../modelle/axt-anfuehrer-10k/30k/100k.glb`) baut `figur-stufen.mjs … axt-anfuehrer --art=waffe`.

## Rundschild (Waffe 1.7, für die Schildträger)
- `rundschild-original.glb` (20 MB): **das Original aus Tripo, unverändert** (29.11.2026, direkt im Chat):
  1,91 Mio. Dreiecke, Farbe/ORM/Normal in 4K, gltfpack/Meshopt. Liegt in der Datei auf der Seite (Scheibe in der
  y-z-Ebene). Fassungen mit `figur-stufen.mjs … rundschild --art=schild` (aufrecht, Buckel nach +z, Mitte im
  Ursprung); sie kommen erst ins Repo, wenn der Schildträger sein Skelett hat.

## Schwert (Waffe 1.9, für die Dorfwache)
- `schwert-original.glb` (17 MB): **das Original aus Tripo, unverändert** (29.11.2026, direkt im Chat): 1,61 Mio.
  Dreiecke, 4K. Fassungen mit `figur-stufen.mjs … schwert --art=schwert` (Parierstange unten, Schneiden nach ±z).

## Langhaus (Gebäude 1.10)
- `langhaus-original.glb` (24 MB): **das Original aus Tripo, unverändert** (29.11.2026, direkt im Chat): 1,94 Mio.
  Dreiecke, 4K. Grundfläche 0,72 × 0,98, Höhe 0,42 (Einheiten der Datei; die Tür liegt an einer Langseite).
  Fassungen mit `figur-stufen.mjs … langhaus --art=gebaeude`.

## Hütte (Gebäude 1.11) und Vorratshaus (Gebäude 1.12)
- `huette-master.glb` (15 MB) und `vorratshaus-master.glb` (15 MB): **alle Dreiecke (1,92 und 1,88 Mio.), gepackt**,
  Texturen unverändert. Gebaut am 29.11.2026 aus den Exporten des Users per Drive-Link (je 61 MB, ungepackt, von der
  Tripo-Web-Seite, **Texturen nur 2048 Pixel**). Die Originale liegen nur in seinem Drive. Auf den Boden gestellt und
  mittig, doppelte Punkte zusammengelegt. Beide stehen auf einer quadratischen Erdplatte (so verlangte es der Prompt).

## Wachturm (1.13) und Langschiff (1.14), 29.11.2026, direkt im Chat
- `wachturm-original.glb` (19 MB, 1,89 Mio. Dreiecke, 4K) und `langschiff-original.glb` (19 MB, 1,96 Mio., 4K):
  Originale aus Tripo, unverändert. Fassungen mit `figur-stufen.mjs … --art=gebaeude`.

## Gruppe 3 (Figuren für spätere Etappen), 29.11.2026
Je Figur das Original bzw. der Master und die ZIP für Mixamo (`<name>-fuer-mixamo.zip`, 24.000 Dreiecke):
- `speertraeger-original.glb` (21 MB, 1,95 Mio., 4K, im Chat), ZIP 182 cm.
- `berserker-original.glb` (20 MB, 1,94 Mio., 4K, im Chat), ZIP 195 cm.
- `seherin-original.glb` (19 MB, 1,87 Mio., 4K, im Chat), ZIP 165 cm.
- `bogenschuetze-feind-master.glb`, `hauptmann-master.glb`, `fuerst-master.glb` (je 15 MB, alle Dreiecke, gepackt):
  aus Drive-Links, 57–59 MB ungepackt, Texturen 2K; Originale nur im Drive des Users. ZIPs 175 / 185 / 180 cm.

## Zweiter Stapel vom 29.11.2026 (Gruppen 2, 3 und 4)
Originale (direkt im Chat, 4K): `stab-seherin-original.glb`, `draugr-original.glb` (+ ZIP 180 cm), `drache-original.glb`,
`trainingsplatz-original.glb`. Gepackte Master mit allen Dreiecken (Drive-Exporte, 2K, Originale nur im Drive):
`speer-master.glb`, `frostriese-master.glb` (+ ZIP 220 cm), `seeschlange-master.glb`, `schmiede-master.glb`,
`methalle-master.glb`. Waffen mit `--art=waffe`, Gebäude und die zwei Tiere (Drache, Seeschlange) mit `--art=gebaeude`.

## Dritter Stapel vom 29.11.2026 (Gruppe 2)
Originale (direkt im Chat, 4K): `runenstein-original.glb`, `holzfaellerlager-original.glb`, `fischerhuette-original.glb`.
Gepackte Master (Drive-Exporte, 2K, Originale nur im Drive): `werft-master.glb`, `eisenmine-master.glb`,
`palisade-master.glb`. Alle mit `--art=gebaeude`.

## Einfache Axt (1.6, für die Axtkämpfer)
- `axt-einfach-master.glb` (13 MB, alle 1,95 Mio. Dreiecke, gepackt): aus dem Drive-Export des Users (62 MB, 2K), Original
  nur in seinem Drive. Fassungen mit `figur-stufen.mjs … axt-einfach --art=waffe --dreh=89`: Ohne `--dreh` zeigte die
  Klinge nach hinten, weil die lose Lederschnur am Griff die Linie des Schafts verschiebt.

## Bogen (1.8, für die Bogenschützin)
- `bogen-original.glb` (19 MB, 1,69 Mio. Dreiecke, 4K, direkt im Chat, 29.11.2026). Tripo machte die Sehne als dickes
  Band. Der User behält ihn trotzdem (ein zweiter Versuch ohne Sehne wurde in Tripo ein dicker Keil mit Loch).
  Fassungen deshalb immer mit `figur-stufen.mjs … bogen --art=bogen --sehne=0.2`: zieht die Sehne auf ein Fünftel
  ihres Querschnitts zusammen (erkannt an der Lücke zum Wurfarm und an ihren zusammenhängenden Netz-Stücken).

## Schildmaid (3.3)
- `schildmaid-original.glb` (22 MB, 1,93 Mio. Dreiecke, 4K, direkt im Chat, 29.11.2026) und
  `schildmaid-fuer-mixamo.zip` (170 cm).

## Tor der Palisade (2.10)
- `tor-original.glb` (21 MB, 1,93 Mio. Dreiecke, 4K, direkt im Chat, 29.11.2026). `--art=gebaeude`.

## Dorfwache (Gegner)
- `dorfwache-original.glb` (18 MB): **das Original aus Tripo, unverändert** (28.11.2026, Tripo-App, direkt im Chat):
  1,88 Mio. Dreiecke, Farbe/ORM/Normal in 4K, gltfpack/Meshopt, ohne Skelett, schaut nach +x.
- `dorfwache-fuer-mixamo.zip` (1,0 MB): Hilfsfigur für Mixamo, 24.000 Dreiecke, 178 cm.
- `mixamo/dorfwache/` (kommt noch): wie beim Axtkämpfer.

## Kulisse: Kiefer (29.11.2026)
- `kiefer-master.glb` (15 MB, alle 1,94 Mio. Dreiecke, gepackt): aus dem Drive-Export des Users (58 MB, 2K), Original
  nur in seinem Drive. Gut: dichte Nadelbüschel, Aststummel am Stamm, Wurzeln liegen oben auf (keine Erdplatte).
  Fassungen mit `figur-stufen.mjs … kiefer --art=gebaeude`; 30k sieht wie 300k aus. Ersetzt die Kegel-Bäume im Probekampf.

## Kulisse: Felsen (29.11.2026)
- `felsen-master.glb` (15 MB, alle 1,95 Mio. Dreiecke, gepackt): Drive-Export des Users (59 MB, 2K), Original nur in
  seinem Drive. Gut: ein großer runder Findling und kleinere Steine, Moos, Risse (die Risse wirken etwas wie ein
  Panzer-Muster). `--art=gebaeude`; 30k sieht wie 300k aus.

## Kulisse: Birke (29.11.2026)
- `birke-master.glb` (15 MB, alle 1,83 Mio. Dreiecke, gepackt): Drive-Export des Users (55 MB, 2K), Original nur in
  seinem Drive. **Schwach:** weiße Rinde gut, aber statt einer Krone nur wenige große, blasse Blattklumpen an dünnen
  Ästen; wirkt kahl. Der User entscheidet (behalten, neu erzeugen oder nur Kiefern nehmen).

## Schatztruhe und Keule des Frostriesen (29.11.2026, direkt im Chat, 4K)
- `truhe-original.glb` (20 MB, 1,89 Mio. Dreiecke): gut. Eichenholz mit Eisenbändern und Nieten, Schloss, Deckel halb
  offen; der Inhalt ist dunkel (eher Ketten und Reifen als glänzende Münzen). `--art=gebaeude`.
- `keule-frostriese-original.glb` (21 MB, 1,91 Mio. Dreiecke): sehr gut. Knorriger Stamm, Eisenbänder mit Nieten, Eis am
  Kopf, Lederwicklung am Griff. `--art=waffe` (Ausrichtung wird erkannt).

## Feuerstelle (29.11.2026, direkt im Chat, 4K)
- `feuerstelle-original.glb` (24 MB, 1,97 Mio. Dreiecke): gut. Steinring, aufgeschichtete Scheite, Asche,
  Bratspieß auf zwei Astgabeln, wie verlangt ohne Flammen (Feuer, Funken, Rauch und Licht kommen aus dem Code).
  `--art=gebaeude`; 30k sieht wie 300k aus. Für das Dorf in 3D (vom User noch zu bestätigen).

## Baumaterial (29.11.2026)
- `baumaterial-master.glb` (15 MB, alle 1,92 Mio. Dreiecke, gepackt): Drive-Export des Users (60 MB, 2K), Original nur in
  seinem Drive. Gut: Stapel aus groben Stämmen, daneben Bretter, oben Holzhammer und Seil. `--art=gebaeude`.
  Für Bauplätze im Dorf in 3D (vom User noch zu bestätigen).

## Baugerüst (29.11.2026)
- `geruest-master.glb` (17 MB, alle 1,88 Mio. Dreiecke, gepackt): Drive-Export (2K), Original nur im Drive des Users.
  Gut: Stangen mit Seil gebunden, Bretterboden, Leiter. `--art=gebaeude`. Im Dorf neben einem Gebäude im Ausbau.

## Boden-Bilder (30.11.2026)
- `boden/gras-karte.png`, `erde-karte.png`, `sand-karte.png`, `weg-karte.png`: aus Gemini, vorläufig nur als
  Ausschnitt aus Bildschirmfotos (mit runden Ecken und Knopf). Gras und Erde gut, Sand nur in Ordnung, Weg nicht
  benutzt. Sobald die Original-Bilder da sind, hier ablegen und die Spiel-Fassungen neu bauen.
- Originale (30.11.2026, je 1024²): `boden/gras-original.webp`, `erde-original.webp`, `weg-original.webp` (nicht
  benutzt), `sand-neu-original.webp` (neuer Sand nach dem zweiten Prompt, gleichmäßig mit Muscheln). Gras und Sand
  sind von Gemini im Bild selbst 2×2 wiederholt; `boden-kachel.py` gleicht die Flecken aus. Die `*-karte.png`
  (Bildschirmfotos) sind damit überholt.

## Stufen für das eigene Dorf (ab 1.12.2026)
- `langhaus-stufe2-original.glb` (24 MB, 1,93 Mio. Dreiecke, 4K): S.1 Langhaus Stufe 2. Sehr gut: Steinsockel,
  Schindeldach, Drachenköpfe an beiden Giebeln, Doppeltür mit zwei bemalten Schilden, Anbau mit eigener Tür, Brennholz.
- `langhaus-stufe3-master.glb` (15 MB, alle 1,81 Mio. Dreiecke, gepackt; Original 59 MB nur im Drive des Users): S.2
  Langhaus Stufe 3. Sehr gut: Stein-Erdgeschoss, Holz darüber, Drachenköpfe, geschnitzte Doppeltür mit Pfosten, Reihen
  bemalter Schilde an beiden Seiten, rote und blaue Banner.
- `palisade-stufe3-master.glb` (15 MB, alle 1,84 Mio. Dreiecke, gepackt; Original 58 MB nur im Drive): S.19 neu,
  Palisade Stufe 3. Sehr gut: Feldsteinmauer, darauf durchgehend spitze Stämme mit Eisenbändern, Enden gerade.
- `palisade-stufe2-master.glb` (15 MB, alle 1,88 Mio. Dreiecke, gepackt; Original 63 MB nur im Drive): S.18 neu,
  Palisade Stufe 2. Sehr gut: dichte spitze Stämme mit Eisenbändern auf Feldstein-Fundament, kein Steg, Enden gerade.
- `wachturm-stufe2-original.glb` (19 MB, 1,92 Mio. Dreiecke): S.16 Wachturm Stufe 2. Gut, aber dem ersten Wachturm ähnlich
  (kräftigere Beine auf Steinfüßen, geschlossene Plattform, Leiter, Horn).
- `wachturm-stufe3-master.glb` (16 MB, alle 1,90 Mio. Dreiecke, gepackt; Original 66 MB nur im Drive): S.17 Wachturm
  Stufe 3. Sehr gut: steinerner Unterbau mit Tür, Holzgeschoss mit Brüstung voller Schilde, steiles Dach.
- `lehmgrube-stufe1/2/3-master.glb` (je etwa 15 MB, alle Dreiecke, gepackt; Originale 62–67 MB nur im Drive): S.5–S.7
  Lehmgrube. Alle sehr gut: 1 Grube mit Holzrahmen, Leiter, Eimern; 2 Holzwände, Rampe, Trockenschuppen mit Ziegeln;
  3 Seilzug, Brennofen aus Ziegeln, Ziegel-Paletten, langer Trockenschuppen.
- `holzfaellerlager-stufe2-master.glb` (15 MB, alle Dreiecke, gepackt; Original 63 MB nur im Drive): S.3
  Holzfällerlager Stufe 2. Gut: Blockhütte auf Steinsockel, offener Schuppen voller Brennholz, Karren, Sägebock,
  Hackklotz mit Axt. Im Spiel um 270° gedreht, damit Hüttentür und Karren nach vorn zeigen.
- `eisenmine-stufe2-original.glb` (23 MB, 1,97 Mio. Dreiecke, 10.12.): S.8 Eisenmine Stufe 2. Gut: Stollen im Fels mit
  Holzrahmen und Tür, Gleise mit zwei Erzkarren, Werkzeughütte, Erzhaufen. Im Spiel um 270° gedreht (Stollen nach vorn).
- `vorratshaus-stufe2-master.glb` (16 MB, alle Dreiecke, gepackt; Original 62 MB nur im Drive, 10.12.): S.10 Vorratshaus
  Stufe 2. Sehr gut: Speicher auf Steinsäulen, Treppe, Vordach mit Fässern, Säcken und Kisten.
- `schmiede-stufe2-master.glb` (16 MB, alle Dreiecke, gepackt; Original 63 MB nur im Drive, 10.12.): S.12 Schmiede
  Stufe 2. Gut: offene Werkstatt mit Esse, Blasebalg, zwei Ambossen, Waffenregal; das Dach ist heller als im Bild.
- `trainingsplatz-stufe2-original.glb` (19 MB, 11.12.): S.14 Trainingsplatz Stufe 2. Gut: Zaun, Strohpuppen,
  Übungspfähle, Ständer mit Waffen und Schilden, Unterstand mit Bank, Zielscheibe. Daraus `vikings/modelle/dorf/trainingsplatz-s2.glb`.
- `vorratshaus-stufe3-original.glb` (23 MB, 11.12.): S.11 Vorratshaus Stufe 3. Gut: langes Lagerhaus, unten Stein, oben
  Holz, Seilzug am Giebel, viele Fässer, Säcke, Kisten und Felle. Daraus `vikings/modelle/dorf/vorratshaus-s3.glb`.
- `mixamo/axtkaempfer/` (4.12.): Mixamo-Bewegungen des Axtkämpfers als FBX: breathing-idle (mit Figur), running,
  attack-downward, attack-horizontal, walking-to-dying. Daraus `vikings/modelle/axtkaempfer-80k.glb` und `-250k.glb`.
- `mixamo/schildtraeger/`, `mixamo/draugr/`, `mixamo/frostriese/` (4.12.): dieselben fünf Bewegungen je Figur.
- `mixamo/hauptmann/` (4.12.): dieselben fünf Bewegungen.
