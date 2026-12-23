# Funkenflug

*[Deutsch](README.md) | English*

**Draw a schematic, check it, lay it out on stripboard and look at it in 3D before the soldering iron is hot.**

[![Checks](https://github.com/HasoSchno70/Funkenflug/actions/workflows/pruefen.yml/badge.svg)](https://github.com/HasoSchno70/Funkenflug/actions/workflows/pruefen.yml)
[![Drachenhauch 2026.62+](https://img.shields.io/badge/Drachenhauch-2026.62%2B-ff8a3d)](https://github.com/HasoSchno70/Drachenhauch/releases/latest)
![GTK 3](https://img.shields.io/badge/GTK-3-4a90d9)
![License: MIT or Apache-2.0](https://img.shields.io/badge/license-MIT%20or%20Apache--2.0-green)

![Schematic of an alternating flasher with NE555](docs/bilder/en/schaltplan.png)

Funkenflug (German for "flying sparks") is a schematic editor for hobbyists.
One document holds the schematic and the prototyping board that goes with it,
and the program keeps comparing the two: a missing connection shows as a
ratsnest line, a short circuit turns red.

It is the successor to SparkNode, an earlier Python program by the same author,
written in [Drachenhauch](https://github.com/HasoSchno70/Drachenhauch), a
modern BASIC.

## Pictures

| | |
|---|---|
| **Stripboard layout**<br>![Board](docs/bilder/en/platine.png) | **The same board in 3D**<br>![Board in 3D](docs/bilder/en/platine3d.png) |
| **37 built-in symbols**<br>![Library](docs/bilder/en/bibliothek.png) | **Printout with title block**<br>![Printout](docs/bilder/en/ausdruck.png) |

The circuit in the pictures is included as
[beispiel/blinker_en.fkn](beispiel/blinker_en.fkn): two LEDs taking turns about
one and a half times a second.

## What it does

- **Schematic:** parts, wires, labels, buses, several sheets and subsheets,
  which can be used more than once. Wires follow when you drag a part.
- **Checking (ERC):** open pins, duplicate references, shorted supplies,
  outputs driving each other. A click takes you to the spot.
- **Your own parts:** from a pin list or drawn with the mouse.
- **KiCad:** open schematics (`.kicad_sch`), search symbol libraries
  (`.kicad_sym`), export a netlist for Pcbnew.
- **Board:** perfboard or stripboard, parts placed for you, jumpers suggested,
  strips cut.
- **3D:** rotate and zoom, also from the solder side, resistors with the colour
  bands of their value.
- **Simulation** with ngspice: operating point, transient, frequency response.
- **Output:** PDF, SVG, PNG and print, the board at 1:1 with a work list,
  project report, bill of materials, SPICE netlist and Gerber data for the
  board house.

The interface speaks German and English, following the system language. Every
function is described in the **[manual](docs/handbuch.md)**, which is in German.

## Getting started

1. Install **Drachenhauch 2026.62 or newer** from the
   [release page](https://github.com/HasoSchno70/Drachenhauch/releases/latest);
   it includes `dhrt`.
2. Provide **GTK 3**: usually present on Linux (`libgtk-3-0`), on macOS with
   `brew install gtk+3`, on Windows from MSYS2 in the PATH or from a program
   that ships it (Inkscape, GIMP).
3. Get this repository and start it:

```
git clone https://github.com/HasoSchno70/Funkenflug
cd Funkenflug
dhrt run main.dh -- beispiel/blinker_en.fkn
```

Only the simulation needs **ngspice** as a library on top; without it,
everything else works as usual.

Funkenflug is used and tested on Windows. On Linux, CI checks the core without
a window; there is no automatic check on macOS.

## The most useful keys

| Key | |
|---|---|
| `A` `W` `L` `B` `M` | select, wire, label, bus, measure |
| `R` `X` `Y` | rotate, mirror left/right, mirror up/down |
| `E` or double click | edit a part |
| `F2` | rename a net everywhere |
| `Ctrl+F` | find and replace |
| `Ctrl+Z` `Ctrl+Y` | undo, redo |
| wheel, middle button | zoom, pan |

## Contributing

```
dhrt test tests/pruef                                       # all checks
dhrt run main.dh -- --foto picture.png                      # self-test of the interface
dhrt run main.dh -- --bilder FOLDER beispiel/blinker_en.fkn # the pictures above
```

The self-test operates the program including its dialogs and reports `ok` or
`FEHLER` (error) for each check. `FUNKENFLUG_SPRACHE=en` runs it in English. The
[manual](docs/handbuch.md#aufbau) explains how the source is organised.

## Origin

Until November 2026 Funkenflug lived in the Drachenhauch repository, and its
history came along. References such as `HasoSchno70/Drachenhauch#431` in the
commits point to the pull requests of that time. The GTK bindings come from
[Glutfaden](https://github.com/HasoSchno70/Glutfaden).

## License

[MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), at your choice, like Drachenhauch itself.
