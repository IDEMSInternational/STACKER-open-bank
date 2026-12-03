GOAL: Find an area in square metres from a length and width given in centimetres.
DESCRIPTION: A demonstration of the units input and the units answer tests. The student finds the area of a pool whose length and width are given in centimetres and enters the area with its units in one units box (`ans1`).
STRUCTURE: One part, one units input, one PRT (`prt1`) with three nodes.
RANDOMIZATION: `len` is an integer from 2000 to 4999 cm and `width` from 500 to 899 cm.
ANSWER TESTS: Node 0 uses the strict units test with absolute tolerance 0.1 against `ta1`, the area len times width over 10000 in m^2, for full marks. Otherwise node 1 accepts the right quantity in other compatible units (such as cm^2) for 0.5. Otherwise node 2 checks the area divided by 100 only (`uw2`).
FEEDBACK: The right area in wrong units gets 0.5 and is told the units are wrong; dividing by 100 only once gets 0 and a reminder to convert carefully for areas. No worked solution.
KEYWORDS: scientific units, unit conversion, area, square metres, centimetres to metres, rectangle area, units input, STACK feature demo, secondary school

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
