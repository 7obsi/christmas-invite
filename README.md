# Weihnachtsfest am Roiderhof

Animierte Einladung für das Weihnachtsfest am Freitag, 25. Dezember 2026, um 15 Uhr. Vier Comicfiguren spielen in einem verschneiten Hirschgehege Weihnachtslieder, daneben steht ein Pizzaofen.

Alles steckt in `index.html`: Markup, CSS, JavaScript, Zeichnungen (SVG aus dem Code) und Klang (Web Audio). Es gibt keinen Build-Schritt, keine Pakete und keine Bild- oder Tondateien. Von außen kommen nur die Google-Schriften „Lilita One“ und „Figtree“; ohne Netz greifen Ersatzschriften.

## Starten

`index.html` im Browser öffnen, oder im Ordner:

```
python3 -m http.server 8000
```

und `http://localhost:8000` aufrufen. Die Musik startet beim Öffnen von selbst, wenn der Browser das erlaubt. Die meisten sperren Ton ohne Berührung, dann startet sie beim ersten Tippen irgendwo auf der Seite (`autostart()`).

## Aufbau des Skripts

Die Abschnitte sind im Code mit `=====` markiert.

| Abschnitt | Inhalt | Wichtige Namen |
|---|---|---|
| 1. Einstellungen | Farben, Größe, Position der Figuren, Instrumentenliste | `FIGUREN`, `INSTR` |
| 2. Musik | Lieder, Akkorde, Begleitmuster, Rollenverteilung | `SONGS`, `AK`, `BEGL`, `TROM`, `FUEHRT`, `noten()` |
| 3. Klang | Synthese je Instrument | `zupf`, `halte`, `blech`, `schlag`, `klang()` |
| 4. Taktuhr | Startzustand, Zeit in Schlägen, Vorausplanung | `S`, `beat()`, `plan()`, `vorlauf()` |
| 5. Zeichnung | Hintergrund, Hirsche, Ofen, Köpfe, Mützen, Körper, Instrumente | `szene`, `hirsch`, `LAEUFER`, `pizzaofen`, `traktor`, `buehne`, `kopf`, `hut`, `rumpf`, `BAU` |
| 6. Gelenke und Bewegung | Arme und Beine, Handhaltung, Bild für Bild | `gelenk`, `SPIEL`, `schuss`, `abholen`, `pizzaregen`, `zeichne()` |
| 7. Bedienung | Knöpfe, Regler, Start und Stopp | `wahl`, `start`, `stopp`, `los` |

### Figuren

Reihenfolge von links nach rechts, gleich dem Index in `FIGUREN` und `S.inst`:

| Index | `art` | Aussehen | Instrument beim Start |
|---|---|---|---|
| 0 | `frau` | blonder Bob, schwarze Brille, Nikolausmütze | Gitarre |
| 1 | `jung` | braune Haare, transparente Brille, Wichtelmütze | Schlagzeug |
| 2 | `locken` | dunkle Locken, Kinnbart, Rentiergeweih, Ohrring nur am linken Ohr | Trompete |
| 3 | `mann` | graue Haare, Bommelmütze | Tenorhorn |

### So hängt es zusammen

- `noten()` erzeugt je Figur eine Liste von Tönen, Zeit in Schlägen. Klang und Bewegung lesen dieselbe Liste, deshalb bleiben sie im Takt.
- `SPIEL[instrument]` liefert für jeden Moment zwei Handpositionen. `gelenk()` berechnet daraus die Ellbogen.
- Koordinaten: Die Szene ist 2000 × 720 groß. Jede Figur hat ihren Nullpunkt zwischen den Füßen, y zeigt nach unten, der Kopf liegt bei etwa y = -460.
- `MASS` ist die Größe der Band im Bild (Zoom).
- Der große Christbaum mit den Pizzaecken steht auf der Wiese: `tanne(..., 1)` in der Gruppe `#pizzabaum`, Lage der Ecken in `ECKEN`. Größe und Platz (eigene Werte fürs Handy) setzt `rahmen`.
- Am Handy im Hochformat setzt `rahmen` einen eigenen, engeren Bildausschnitt und stellt Ofen und Baum nach vorne. Das passende CSS steht unter „Handy hochkant“; beide nutzen dieselbe Bedingung.

## Häufige Änderungen

- **Einladungstext:** im HTML unter `<div class="text">`.
- **Schild:** Text „Roiderhof“ in `szene()`.
- **Besetzung beim Start:** `inst` in `S`. Der Knopf „Blasmusik“ hat dieselbe Liste noch einmal.
- **Neues Lied:** Eintrag in `SONGS`. `bar` ist die Zahl der Schläge pro Takt, `ch` ein Akkord je Takt, `mel` die Melodie als `Note:Länge` (ohne Länge = 0.5, Pause = `r`). Die Summe der Längen muss Takte mal `bar` ergeben. `auf` ist die Länge des Auftakts; er steht am Ende der Melodie.
- **Neues Instrument:** Eintrag in `INSTR`, `BAU` (Zeichnung) und `SPIEL` (Hände), dazu ein Zweig in `klang()` und ein Platz in `FUEHRT`.
- **Hirsche:** laufende in `LAEUFER`, stehende als `hirsch(...)`-Aufrufe in `szene()`.

## Verstecktes

Über einem Hirsch wird der Mauszeiger zum Fadenkreuz. Ein Klick erschießt ihn, die Musik stoppt, und alle sind traurig. Dann kommt ein Traktor, hebt den Hirsch mit dem Kran auf den Anhänger, zurrt ihn mit Gurten fest und fährt weg. Danach spielt die Musik ab dem Takt weiter, in dem sie abbrach (nur wenn sie vorher lief). Mehrere Hirsche werden nacheinander abgeholt. Abgeholte Hirsche kommen erst nach dem Neuladen wieder. Zeichnung: `traktor()`, Ablauf: `abholen()`. Beladen fährt er zum näheren Bildrand, damit die Band den Hirsch nicht verdeckt.

Ein Klick auf den Pizzaofen lässt viele Pizzen herausfliegen (`pizzaregen()`, `pizzaflug()`).

## Offen

- Eine genaue Adresse fehlt.
- Es gibt keinen Absender und keinen Weg, zu- oder abzusagen.
- Die Melodien sind aus dem Gedächtnis gesetzt und nicht nach Gehör geprüft.

## Hinweise

- Die Seite hat eine helle und eine dunkle Fassung (Nacht) über `light-dark()` und achtet auf `prefers-reduced-motion`.
- Die Lieder sind alt und gemeinfrei: „Jingle Bells“, „O Tannenbaum“, „Stille Nacht“.
