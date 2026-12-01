GOAL (non-negotiable): Convert a length and a width given in centimetres into an area in square metres, and state the answer with correct units.
Kind of task: calculate
What the course has taught: unit conversion between cm and m; area of a rectangle; squaring a unit; dimensional analysis for area; entering units in an answer box
Source: Features/Scientific-units.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Give the area of the pool in square metres, entering the value with its units.
RANDOMIZATION (negotiable): - len: integer 2000..4999
- width: integer 500..899
ANSWER TESTS (negotiable): units answer box; counts as right: with units; right answer stackunits(len*width/10000,m^2)
FEEDBACK (negotiable): mistake `stackunits((len*width)/100,m^2)`, scores 0, hint: Dividing by 100 only once is too small a correction. Each centimetre-to-metre step divides by 100, and an area involves two such steps, so the total divisor is 10000.
Marking: penalty 0.1
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: unit conversion between cm and m; area of a rectangle; squaring a unit; dimensional analysis for area; entering units in an answer box, scientific units; area conversion; cm to m squared; rectangle area; pool area; unit conversion; square metres; units input
