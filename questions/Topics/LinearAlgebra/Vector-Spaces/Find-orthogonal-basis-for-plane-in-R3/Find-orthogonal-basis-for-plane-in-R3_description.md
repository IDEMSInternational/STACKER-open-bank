GOAL: The student practises finding an orthogonal basis for a plane through the origin in R3 given by its equation.
DESCRIPTION: The student sees a plane ax + by + cz = 0 and enters an orthogonal basis as a set of column vectors written with c(...) in an algebraic input `stu_basis`. A hint box explains the checks to make.
STRUCTURE: One part, one PRT `prt_basis` with four nodes: form, spans the plane, independent, orthogonal.
RANDOMIZATION: The normal vector `nn` is three distinct values from -4 to 4 (non-zero), scaled to lowest integers; the key basis comes from cross products with the normal.
ANSWER TESTS: Using the vectorspaces contrib library: the answer must be a set of column vectors, span the plane, be linearly independent, and its first two vectors must have dot product 0; only then does it score 1.
FEEDBACK: Wrong form, not spanning, dependent, and not orthogonal each get a message. Penalty 0.5. No worked solution.
KEYWORDS: orthogonal basis, plane in R3, subspace, normal vector, cross product, Gram-Schmidt, linear independence, dot product, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
