GOAL (non-negotiable): Tests whether a plane's point p must be the zero vector to contain the origin, by finding a counter-example with p nonzero.
Kind of task: justify
What the course has taught: vector equation of a plane; direction vectors; linear independence; cross product and normal vector; normal form of a plane; dot product
Source: Topics/LinearAlgebra/Equation-plane-counter-example.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) say whether the claim that a plane passes through the origin only when p = 0 is true or false (choose the right option).
(2) give a point p, not zero, on a plane through the origin (the counter-example's p).
(3) give direction vector u for the counter-example plane.
(4) give direction vector v for the counter-example plane, independent of u.
RANDOMIZATION (negotiable): (none)
ANSWER TESTS (negotiable): Part 1: boolean answer box; counts as right: the right option
Part 2: matrix answer box; counts as right: any equivalent form; right answer matrix([1],[0],[0])
Part 3: matrix answer box; counts as right: any equivalent form; right answer matrix([1],[0],[0])
Part 4: matrix answer box; counts as right: any equivalent form; right answer matrix([0],[1],[0])
FEEDBACK (negotiable): Part 2: mistake `matrix([0],[0],[0])`, scores 0, hint: Hint: the zero vector is not a valid counter-example, since the claim concerns p not being zero.; mistake `matrix([0],[0],[0])`, scores 0, hint: Hint: the zero vector is not a valid counter-example, since the claim concerns p not being zero.; mistake `0`, scores 0.67, hint: Hint: a scalar 0 is not a vector; enter a 3-component column vector that is nonzero.
Part 3: mistake `matrix([0],[0],[0])`, scores 0, hint: Hint: u must be nonzero, otherwise the plane has no direction and the set of direction vectors is not independent.; mistake `matrix([0],[0],[0])`, scores 0, hint: Hint: u must be nonzero, otherwise the plane has no direction and the set of direction vectors is not independent.; mistake `0`, scores 0.67, hint: Hint: a scalar 0 is not a vector; enter a 3-component column vector.
Part 4: mistake `matrix([0],[0],[0])`, scores 0, hint: Hint: v must be nonzero and not a multiple of u, otherwise u and v are linearly dependent.; mistake `matrix([0],[0],[0])`, scores 0, hint: Hint: v must be nonzero and not a multiple of u, otherwise u and v are linearly dependent.; mistake `0`, scores 0.67, hint: Hint: a scalar 0 is not a vector; enter a 3-component column vector not parallel to u.
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: vector equation of a plane; direction vectors; linear independence; cross product and normal vector; normal form of a plane; dot product, plane through origin, vector equation of plane, counter-example, point p nonzero, direction vectors, linear independence, normal vector, cross product, normal form
