GOAL (non-negotiable): Tests computing the cross product of two 3D vectors, one with a zero middle entry and one with unit entries in the first two places.
Kind of task: calculate
What the course has taught: vector cross product; component formula for cross product in R^3; vector spaces basics
Source: Topics/LinearAlgebra/Vector-Spaces/Vector_Cross_Product.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: the cross product of the two given vectors, entered as a column of three components
RANDOMIZATION (negotiable): - avar: integer 2..6 step 1
- bvar: -rand_with_step(1,5,2)
- cvar: integer 1..7 step 1
ANSWER TESTS (negotiable): matrix answer box; counts as right: any equivalent form; right answer matrix([-bvar,bvar-avar*cvar,avar])
FEEDBACK (negotiable): Marking: penalty 0.5
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: vector cross product; component formula for cross product in R^3; vector spaces basics, cross product, vector product, R3, 3D vectors, component formula, linear algebra
