# Funkenflug

*Deutsch | [English](README.en.md)*

**Schaltplan zeichnen, prüfen, auf Lochraster setzen und in 3D ansehen, bevor der Lötkolben warm ist.**

[![Prüfungen](https://github.com/HasoSchno70/Funkenflug/actions/workflows/pruefen.yml/badge.svg)](https://github.com/HasoSchno70/Funkenflug/actions/workflows/pruefen.yml)
[![Drachenhauch 2026.62+](https://img.shields.io/badge/Drachenhauch-2026.62%2B-ff8a3d)](https://github.com/HasoSchno70/Drachenhauch/releases/latest)
![GTK 3](https://img.shields.io/badge/GTK-3-4a90d9)
![Lizenz: MIT oder Apache-2.0](https://img.shields.io/badge/Lizenz-MIT%20oder%20Apache--2.0-green)

![Schaltplan eines Wechselblinkers mit NE555](docs/bilder/de/schaltplan.png)

Funkenflug ist ein Schaltplan-Editor für Bastler. Ein Dokument hält den
Schaltplan und die Lochraster-Platine dazu, und das Programm vergleicht beide
laufend: Was noch fehlt, steht als Luftlinie da, ein Kurzschluss wird rot.

Es ist die Neufassung von SparkNode, einem früheren Programm desselben Autors
in Python, geschrieben in
[Drachenhauch](https://github.com/HasoSchno70/Drachenhauch), einem modernen
BASIC.

## Bilder

| | |
|---|---|
| **Platine auf Streifenraster**<br>![Platine](docs/bilder/de/platine.png) | **Dieselbe Platine in 3D**<br>![Platine in 3D](docs/bilder/de/platine3d.png) |
| **37 eingebaute Symbole**<br>![Bibliothek](docs/bilder/de/bibliothek.png) | **Ausdruck mit Schriftfeld**<br>![Ausdruck](docs/bilder/de/ausdruck.png) |

Die Schaltung auf den Bildern liegt als [beispiel/blinker.fkn](beispiel/blinker.fkn)
bei: zwei LEDs, die sich rund anderthalbmal in der Sekunde abwechseln.

## Was es kann

- **Schaltplan:** Bauteile, Drähte, Labels, Busse, mehrere Blätter und
  Unterblätter, auch mehrfach eingesetzt. Beim Ziehen wandern die Drähte mit.
- **Prüfen (ERC):** offene Pins, doppelte Referenzen, Kurzschlüsse zwischen
  Versorgungen, Ausgänge gegeneinander. Ein Klick springt zur Stelle.
- **Eigene Bauteile:** aus einer Pinliste oder mit der Maus gezeichnet.
- **KiCad:** Schaltpläne (`.kicad_sch`) öffnen, in Symbolbibliotheken
  (`.kicad_sym`) suchen, Netzliste für Pcbnew ausgeben.
- **Platine:** Lochraster oder Streifenraster, Teile einsetzen lassen, Brücken
  vorschlagen lassen, Streifen trennen.
- **3D:** drehen und zoomen, auch von der Lötseite, Widerstände mit den
  Farbringen ihres Werts.
- **Simulation** mit ngspice: Arbeitspunkt, Zeitverlauf, Frequenzgang.
- **Ausgeben:** PDF, SVG, PNG und Druck, Platine im Maßstab 1:1 mit
  Arbeitsliste, Projektbericht, Stückliste, SPICE-Netzliste und Gerber-Daten
  für den Leiterplattenfertiger.

Die Oberfläche spricht Deutsch und Englisch, je nach Sprache des Systems. Jede
Funktion im Einzelnen steht im **[Handbuch](docs/handbuch.md)**.

## Loslegen

1. **Drachenhauch 2026.62 oder neuer** von der
   [Release-Seite](https://github.com/HasoSchno70/Drachenhauch/releases/latest)
   installieren, es bringt `dhrt` mit.
2. **GTK 3** bereitstellen: unter Linux meist schon da (`libgtk-3-0`), unter
   macOS mit `brew install gtk+3`, unter Windows aus MSYS2 im PATH oder aus
   einem Programm, das es mitbringt (Inkscape, GIMP).
3. Dieses Repo holen und starten:

```
git clone https://github.com/HasoSchno70/Funkenflug
cd Funkenflug
dhrt run main.dh -- beispiel/blinker.fkn
```

Nur für die Simulation braucht es zusätzlich **ngspice** als Bibliothek; fehlt
sie, läuft alles andere wie sonst.

Bedient und geprüft wird Funkenflug unter Windows. Unter Linux prüft die CI
die Rechenkerne ohne Fenster; unter macOS läuft keine automatische Prüfung.

## Die wichtigsten Tasten

| Taste | |
|---|---|
| `A` `W` `L` `B` `M` | Auswahl, Draht, Label, Bus, Messen |
| `R` `X` `Y` | drehen, spiegeln links/rechts, oben/unten |
| `E` oder Doppelklick | Bauteil bearbeiten |
| `F2` | Netz überall umbenennen |
| `Strg+F` | suchen und ersetzen |
| `Strg+Z` `Strg+Y` | rückgängig, wiederholen |
| Mausrad, mittlere Taste | zoomen, verschieben |

## Mitentwickeln

```
dhrt test tests/pruef                                    # alle Prüfungen
dhrt run main.dh -- --foto bild.png                      # Selbsttest der Oberfläche
dhrt run main.dh -- --bilder ORDNER beispiel/blinker.fkn # die Bilder oben
```

Der Selbsttest bedient das Programm samt seinen Dialogen und meldet je Prüfung
`ok` oder `FEHLER`. Wie der Quelltext aufgeteilt ist, steht im
[Handbuch](docs/handbuch.md#aufbau).

## Herkunft

Bis November 2026 lag Funkenflug im Repo von Drachenhauch, die Geschichte ist
mitgekommen. Verweise wie `HasoSchno70/Drachenhauch#431` in den Commits zeigen
auf die Pull Requests von damals. Die Anbindung an GTK stammt aus
[Glutfaden](https://github.com/HasoSchno70/Glutfaden).

## Lizenz

Wahlweise [MIT](LICENSE-MIT) oder [Apache 2.0](LICENSE-APACHE), wie Drachenhauch selbst.
