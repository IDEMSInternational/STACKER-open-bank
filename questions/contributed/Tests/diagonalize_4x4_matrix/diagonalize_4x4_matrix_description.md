GOAL: The student diagonalises a given 4×4 integer matrix A. They enter a diagonal matrix D and an invertible matrix P with A = P D P⁻¹ (equivalently AP = PD). The question tests computing eigenvalues and finding a full set of independent eigenvectors (calculate).

DESCRIPTION: The student sees A and is asked for D and P. It is a single part with two 4×4 matrix inputs, ansD (D) and ansP (P). The text says the columns of P must be in the same order as the diagonal entries of D. Both inputs accept real numbers only. Letters, i and some function words (eigenvalues, charpoly and similar) are refused.

STRUCTURE: One part, with the two matrix inputs graded together by one response tree (prt_ansD). Any order of eigenvalues, any scaling of eigenvectors and any basis of an eigenspace is accepted, provided the columns of P match the order of the diagonal of D. Every variant is diagonalisable.

RANDOMIZATION:
- A = P0·D0·P0⁻¹, so A has integer entries.
- D0 is diagonal. One eigenvalue r is repeated twice, and two other eigenvalues s and t are single. The values r, s and t are distinct integers in -4..4, drawn from a random permutation of -4..4.
- The position of each eigenvalue on the diagonal is random, from a permutation of [r,r,s,t].
- P0 = Lm·Um, where Lm is unit lower triangular and Um is unit upper triangular. Their off-diagonal entries are random in -1..1, so P0 is unimodular (det = 1) with small entries.
- There are no non-diagonalisable variants.
- The solution method is the same in every variant.

ANSWER TESTS:
- Full marks (1) need all three of these: D diagonal (off-diagonal sum of absolute values is 0), det P ≠ 0, and A·P − P·D = 0 exactly.
- If that fails, the tree checks P's invertibility. Then it checks that D is diagonal and that its sorted diagonal equals the true eigenvalues, with multiplicity.
- Then it checks whether P⁻¹AP is diagonal, which means the columns are eigenvectors in the wrong order. That scores 0.5.
- Everything else scores 0.
- The right form alone earns nothing.

FEEDBACK:
- Correct answer: confirms that D is diagonal, P is invertible and AP = PD.
- P singular: says the columns must be independent and that the repeated eigenvalue needs two independent eigenvectors. Score 0.
- D not diagonal, or its entries are not the eigenvalues with the right multiplicities: says D must be diagonal with the eigenvalues of A, the roots of det(A−λI), the repeated one as often as its multiplicity. Score 0.
- D right and P invertible with P⁻¹AP diagonal, but the column order does not match D: says to match the column order to the diagonal order. Score 0.5.
- D right and P invertible, but some columns are not eigenvectors: says to solve (A−λI)v=0 for each λ. Score 0.
- Worked solution: gives the characteristic polynomial (factored) and the multiplicities. It then describes the null space of A−λI for each eigenvalue and presents P0 and D0 with AP = PD.

IMPLEMENTATION NOTES:
- Grading uses exact CAS checks (A·P = P·D, determinant, sorted diagonal) instead of comparing with the model answer. This is why any valid P is accepted.
- The 0.5 branch (node 3) is reached only when D has the right eigenvalues, P is invertible, and P⁻¹AP is diagonal but A·P ≠ P·D. No test case reaches it yet. A test should be added with the model D and the columns of P swapped, expecting 0.5.
- Node 2 failing, and P singular, are also untested routes.
- A "ansP with one entry off" try changes with the variant: sometimes the changed P still works. It is not kept as a test.
- The validator validate_numeric rejects any input with variables or i.
- The repeated eigenvalue gets a random position, so the order-mismatch case differs by variant.

KEYWORDS: diagonalisation, eigenvalues, eigenvectors, eigenspace, repeated eigenvalue, similarity, matrix input, 4×4, linear algebra, first-year university

QUALITY: 4
