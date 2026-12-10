# Mizan: electromechanical level meter for flour silos (2015-2016)

Mizan measures the level in a silo with a weight on a steel cable.

A motor lowers the weight into the silo. When the weight lands on the surface, the cable
tension drops, a lever in the head unit detects it, and the motor stops.
After a short pause the motor reverses and winds the weight back up. An encoder on the
drum shaft counts how much cable went out. Silo height minus cable length gives the
distance from the roof to the surface at one point; with the silo geometry this gives the
stored volume.

![Mizan control panel, 2016](media/photos/P_20160621_114144.jpg)

## From wheat silos to flour silos

Mizan started as the first prototype of a stock meter for steel wheat silos (18.5 m
across). It worked, but a single point was not enough there: filling leaves a cone and
emptying leaves a funnel, so one reading can miss hundreds of tonnes. That work moved on
to full-surface scanning: see the
[grain silo laser scanner](https://github.com/behmon1984/grain-silo-laser-scanner).
The story, including why one point can be more than 700 tonnes off, is in
[`docs/history.md`](docs/history.md).

Flour storage silos in flour mills were a better fit. They are concrete, often more than
20 metres tall, and full of flour dust. Dust blinds optical and laser sensors; the height
and the concrete walls rule out capacitive and inductive probes. A weight on a cable is
not affected by dust. It is slow, but a mill needs a reading a few times a day.

## Contents

| Folder | What |
| --- | --- |
| `cad/` | SolidWorks parts, assemblies and drawings (my own design): `Bob v2` and `Box v6` head units (sheet metal, sensor chassis, power, flanges), `Arm`; STL and G-code for printed parts; PDF drawings; a parts list with 2016 prices (`.xlsx`) |
| `electronics/` | Panel circuit, Proteus (`.prx`), two versions |
| `plc/` | Delta ISPSoft programs for the DVP-12SE PLC: `Mizan V0.1`, the SFC version `Mizan_SFC V1.0`, and the last bench test `CircuitTest - 1395-04-07` (June 2016) |
| `docs/theory/` | "Theory of computing wheat volume in steel silos" (Persian, autumn 1394 / 2015): volume from measured points as solids of revolution, error analysis; Mathcad worksheets, Maple file, a small Excel calculator |
| `docs/flow-theory/` | A complementary method (Persian, 1394 / early 2016): estimating silo stock from what passes through screw conveyors and chain conveyors, with appendices |
| `docs/*.vsdx` | Assembly workflow and control flowchart (Visio) |
| `media/photos/` | The control panel and the head unit, 2016 (metadata removed) |

The PC software for Mizan is the `fsLevelMeter` application in
[Taraz](https://github.com/behmon1984/taraz-flour-mill-software).

## Hardware at a glance

- Delta DVP-12SE PLC with DVP-PS02 power supply, Ethernet to the PC
- Geared motor with a solid-state relay and reversing relays; Schneider GV2 motor breaker
- Shaft encoder on the cable drum; inductive and optical sensors in the head unit
  ("Inductive-Optic" in the CAD folder names)
- Front panel: Power/Error, Measuring, Returning, Start and Return buttons

## Context

Designed and built by Behrang Montazerzohour (Samaneh Pardaz Faragir Co.).
Datasheets of commercial sensors, correspondence and customer data are not included.

## License

- CAD, electronics and PLC programs: CC BY-SA 4.0
- Documents and photos: CC BY 4.0

See `LICENSE.md`.
