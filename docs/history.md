# How Mizan came about

Summary of my own notes from 2015-2016 (a design journal written in spring 2016 and the
theory booklet in [`theory/`](theory/)). People are not named.

## "It cannot be done"

The idea came from a flour mill that wanted to know how much wheat was in its steel silos
(18.5 m across, 14 m cylinder height, filled from the top centre, emptied through the
floor). I first asked instrument suppliers. Their consultants offered optical, ultrasonic
and radar sensors, until they heard the conditions: steel walls, great height, a very
large surface, heavy dust, humidity and heat. Then they backed off.

One supplier asked for a written specification and forwarded it to a large European level
sensor manufacturer. The answer: given the material and the conditions, there was no way
to determine the stock in the silo. Two instrument suppliers had now told us it could not
be done.

Browsing that manufacturer's catalogue, I found one sensor type that could work: an
electromechanical level sensor, a weight on a cable. The imported unit was far too
expensive once installation and the lack of local service were added. A domestic maker
built a similar gauge for liquid tanks (it could even find the interface between two
liquids from the change in the weight's speed). I borrowed one of their units, without drawings or
documents, tested it and gave it back. The Mizan mechanics, electronics and PLC program
in this repository are my own design.

## One point is not enough

Then the mill's engineer pointed out what changed every calculation. Wheat enters at the
centre and leaves at the centre. Filling builds a large cone, emptying digs a large
funnel. A single reading ignores both, and in a silo this size that can be **more than
700 tonnes** off.

We tried two sensors on the roof and a straight line between the two points. The error
dropped, but stayed far too large to accept. A full solution priced at more than
5 million toman per silo was too expensive for silos that had been running for years.

The theory booklet (autumn 2015) works the other way: measure many points along a radius,
connect them with straight segments and turn the profile around the silo axis (solids of
revolution). On drawn test profiles the method error was 0.17 % for one sample; for
another pair of samples, doubling the number of measured points cut the error from
1.576 % to 0.287 %. These are calculations on drawn shapes, not field measurements.

For a comparison of the usual estimates (throwing stones at the wall, a single sensor
near the wall, a single sensor near the centre) on the same kind of drawn profiles, see
the study in the laser scanner repo:
[How wrong are the usual stock estimates?](https://github.com/behmon1984/grain-silo-laser-scanner/blob/main/docs/traditional-methods.md).
A single point near the centre was off by between −73 % and +84 %; stone-throwing by
between −53 % and +75 %.

## Where it went

The many-points idea led to a rail-mounted version (too heavy, never built) and then to
the laser scanner. Mizan itself found its use in flour storage silos: concrete, over
20 m tall, and so dusty that optical and laser sensors fail. There, one reading a few
times a day is what the mill needs, and a weight on a cable does not care about dust.
