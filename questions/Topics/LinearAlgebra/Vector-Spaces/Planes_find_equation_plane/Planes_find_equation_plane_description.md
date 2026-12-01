GOAL (non-negotiable): Find the equation of a plane given a point on it and its normal vector, by substituting the point into the general form.
Kind of task: calculate
What the course has taught: Plane equation in scalar form ax+by+cz=d; normal vector as coefficients; substituting a point to find d; dot product of normal with position vector.
Source: Topics/LinearAlgebra/Vector-Spaces/Planes_find_equation_plane.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Write the equation of the plane through the given point with the given normal vector, in the form ax+by+cz=d (any equivalent form accepted).
RANDOMIZATION (negotiable): - avar: integer 2..6 step 1
- bvar: -rand_with_step(1,5,2)
- cvar: integer 1..7 step 1
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer avar*x+y+cvar*z = avar*avar+3+cvar*bvar
FEEDBACK (negotiable): Marking: penalty 0.5
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: Plane equation in scalar form ax+by+cz=d; normal vector as coefficients; substituting a point to find d; dot product of normal with position vector., plane equation, normal vector, point on plane, scalar form, 3D geometry, vector spaces, find d, linear algebra
