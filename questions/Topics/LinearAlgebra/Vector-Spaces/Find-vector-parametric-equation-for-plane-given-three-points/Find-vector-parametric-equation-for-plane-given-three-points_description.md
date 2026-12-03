GOAL: The student practises writing a vector parametric equation of the plane through three given points.
DESCRIPTION: The student sees three points in R3 and enters r = r0 + t d1 + s d2 in an algebraic input `ans1`, using c(...) for vectors and any two parameter names.
STRUCTURE: One part, one PRT `prt1` with four nodes: form, fixed point on the plane, first direction in the plane, second direction in the plane.
RANDOMIZATION: The first point has three distinct coordinates from -4 to 4; the other two are scaled cross products of it with (1,0,0) and (0,1,1), which keeps the three points non-collinear.
ANSWER TESTS: Using the vectorgeometry contrib library: the answer must be a linear combination with exactly two direction vectors; the constant vector must lie on the plane and each direction vector must lie in the plane's direction space.
FEEDBACK: Each node reports what it found (how the answer was read, whether the point and each direction lie in the plane). Penalty 0.1, but none for an answer in the wrong form. No worked solution.
KEYWORDS: vector parametric equation, plane through three points, direction vectors, position vector, vector geometry, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
