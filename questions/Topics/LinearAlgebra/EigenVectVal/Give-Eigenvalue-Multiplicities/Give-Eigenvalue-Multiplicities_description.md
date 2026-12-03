GOAL: Find the algebraic and geometric multiplicity of each eigenvalue of a 3×3 matrix and decide whether it is diagonalisable and invertible.
DESCRIPTION: The student is given a 3×3 integer matrix A, its two eigenvalues λ1 and λ2, and its factored characteristic polynomial. Part (a) asks for the algebraic and geometric multiplicity of each eigenvalue (four numerical boxes `stu_alg1`, `stu_geo1`, `stu_alg2`, `stu_geo2`); part (b) asks whether A is diagonalisable and part (c) whether it is invertible (Yes/No drop-downs `stu_diag`, `stu_invert`).
STRUCTURE: Four independent response trees: `prt_1` and `prt_2` (weight 2 each) for the multiplicities of λ1 and λ2, `prt_diag` and `prt_invert` (weight 1 each) for the two yes/no parts.
RANDOMIZATION: λ1 and λ2 are two different integers from -3 to 3. A is P·J·P⁻¹, where J is drawn from four forms (a 2×2 Jordan block for λ1 or for λ2, or a diagonal matrix with λ1 or λ2 repeated) and P is a product of random unit lower and upper triangular integer matrices, so A has integer entries. A is invertible exactly when neither eigenvalue is 0.
ANSWER TESTS: `prt_1` and `prt_2`: half marks for the right algebraic multiplicity and half for the right geometric multiplicity, both computed by the eigenlib library functions. `prt_diag` and `prt_invert`: full marks for the right Yes/No (string match).
FEEDBACK: None beyond right or wrong; there is no worked solution.
KEYWORDS: algebraic multiplicity, geometric multiplicity, eigenvalues, eigenspace dimension, diagonalisable matrix, invertible matrix, Jordan form, characteristic polynomial, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
