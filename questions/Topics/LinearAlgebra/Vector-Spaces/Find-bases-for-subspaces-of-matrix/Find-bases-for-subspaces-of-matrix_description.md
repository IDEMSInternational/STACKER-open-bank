GOAL: The student practises finding bases for the row space, column space and null space of a matrix from its reduced row echelon form.
DESCRIPTION: The student sees a 3x4 matrix A and its RREF and enters three bases as sets of column vectors written with c(...), for the row space (`stu_row`), column space (`stu_col`) and null space (`stu_null`). A hint box suggests checks (equal dimensions of row and column spaces, rank-nullity, orthogonality of row and null spaces).
STRUCTURE: Three independent parts, each with its own PRT (`prt_row`, `prt_col`, `prt_null`) of three nodes: form check, spans the subspace, linearly independent.
RANDOMIZATION: The RREF is one of five 3x4 patterns of rank 1 or 2 with free entries plus or minus 1, 2, 3, 1/2, 1/3, 1/4, 2/3 or 3/4; A is made from it by scaling rows to integers and random row operations.
ANSWER TESTS: Each PRT checks the answer is a set of column vectors (not row vectors), then uses the vectorspaces contrib library to test that it spans the same subspace as the key and is linearly independent; only spanning and independent scores 1.
FEEDBACK: Row vectors are flagged as unexpected form; a set that does not span is told a vector is missing or does not belong; a dependent set is told it is not a basis. Penalty 0.5. No worked solution; the question note lists the bases.
KEYWORDS: row space, column space, null space, basis, reduced row echelon form, rank-nullity theorem, fundamental subspaces, linear independence, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
