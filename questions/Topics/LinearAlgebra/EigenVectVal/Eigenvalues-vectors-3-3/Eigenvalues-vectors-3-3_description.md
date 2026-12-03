GOAL: The student practises finding the three eigenvalues and an eigenvector for each of a diagonalisable 3x3 matrix.
DESCRIPTION: The student sees a 3x3 matrix M and fills three eigenvalue boxes `l1`, `l2`, `l3` (algebraic) and three eigenvector boxes `sev1`, `sev2`, `sev3` (column matrices), one under each eigenvalue.
STRUCTURE: Four PRTs: `ev1`, `ev2`, `ev3` each check one eigenvalue and eigenvector pair; `prt1` checks the set of eigenvalues.
RANDOMIZATION: M = P D P^-1 with eigenvalues `e1` from -1 or -2, `e2` from -3 to -6, and `e3` = 2. The eigenvectors `ev1` and `ev2` have one random entry each; `ev3` is fixed.
ANSWER TESTS: Each of `ev1`, `ev2`, `ev3` gives full marks when M times the vector equals the stated eigenvalue times it and the vector is non-zero, so any order of eigenvalues and any scaling of eigenvectors is accepted. `prt1` gives 0.75 when the set of eigenvalues is right and a further 0.25 when three distinct values are given.
FEEDBACK: A failing pair is shown M times the vector against the eigenvalue times the vector; a zero vector is told eigenvectors cannot be zero; wrong eigenvalues are told so, and repeated ones that there should be three distinct. The worked solution factorises the characteristic polynomial and lists the eigenvectors.
KEYWORDS: eigenvalues, eigenvectors, 3x3 matrix, characteristic polynomial, diagonalisation, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
