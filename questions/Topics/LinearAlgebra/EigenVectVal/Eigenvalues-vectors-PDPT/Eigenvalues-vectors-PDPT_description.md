GOAL (non-negotiable): Find the eigenvalues and eigenvectors of a symmetric 3×3 matrix, then build an orthogonal matrix P and diagonal matrix D with PᵀAP = D.
Kind of task: calculate
What the course has taught: eigenvalues from the characteristic polynomial; eigenvectors for each eigenvalue; orthogonality of eigenvectors of a symmetric matrix; normalising vectors to form an orthogonal matrix; orthogonal diagonalisation PᵀAP = D
Source: Topics/LinearAlgebra/EigenVectVal/Eigenvalues-vectors-PDPT.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) state the first eigenvalue λ₁
(2) give an eigenvector v₁ for λ₁ (may use the answer of part 1: follow-through)
(3) state the second eigenvalue λ₂
(4) give an eigenvector v₂ for λ₂
(5) state the third eigenvalue λ₃
(6) give an eigenvector v₃ for λ₃
(7) give the orthogonal matrix P of normalised eigenvectors
(8) give the diagonal matrix D of eigenvalues
RANDOMIZATION (negotiable): (none)
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: any equivalent form; right answer 0
Part 2: matrix answer box; counts as right: any equivalent form; right answer transpose(v1)
Part 3: algebraic answer box; counts as right: any equivalent form; right answer 3
Part 4: matrix answer box; counts as right: any equivalent form; right answer transpose(v2)
Part 5: algebraic answer box; counts as right: any equivalent form; right answer -2
Part 6: matrix answer box; counts as right: any equivalent form; right answer transpose(v3)
Part 7: matrix answer box; counts as right: any equivalent form; right answer transpose(matrix(u_v1,u_v2,u_v3))
Part 8: matrix answer box; counts as right: any equivalent form; right answer matrix([lambda1,0,0],[0,lambda2,0],[0,0,lambda3])
FEEDBACK (negotiable): Part 1: mistake `ans3*ans4`, scores 0.33, hint: Test your value: multiply A by the eigenvector and compare with λ times that eigenvector. Here they disagree, so this is not the eigenvalue paired with that vector.; mistake `ans5*ans6`, scores 0.33, hint: Test your value: multiply A by the eigenvector and compare with λ times that eigenvector. Here they disagree, so this is not the eigenvalue paired with that vector.; mistake `{lambda1,lambda2,lambda3}`, scores 0, hint: The three eigenvalues must be distinct. Recheck the roots of the characteristic polynomial.
Part 2: mistake `ans3*ans4`, scores 0.33, hint: Test your vector: it must satisfy A times v equals λ times v for the eigenvalue λ₁. Here it does not, so recheck the null space for λ₁.; mistake `ans5*ans6`, scores 0.33, hint: Test your vector: it must satisfy A times v equals λ times v for the eigenvalue λ₁. Here it does not, so recheck the null space for λ₁.; mistake `{lambda1,lambda2,lambda3}`, scores 0, hint: The three eigenvalues must be distinct. Recheck the roots of the characteristic polynomial.
Part 3: mistake `ans3*ans4`, scores 0.33, hint: Test your value: multiply A by the eigenvector and compare with λ times that eigenvector. Here they disagree, so this is not the eigenvalue paired with that vector.; mistake `ans5*ans6`, scores 0.33, hint: Test your value: multiply A by the eigenvector and compare with λ times that eigenvector. Here they disagree, so this is not the eigenvalue paired with that vector.; mistake `{lambda1,lambda2,lambda3}`, scores 0, hint: The three eigenvalues must be distinct. Recheck the roots of the characteristic polynomial.
Part 4: mistake `ans3*ans4`, scores 0.33, hint: Test your vector: it must satisfy A times v equals λ times v for the eigenvalue λ₂. Here it does not, so recheck the null space for λ₂.; mistake `ans5*ans6`, scores 0.33, hint: Test your vector: it must satisfy A times v equals λ times v for the eigenvalue λ₂. Here it does not, so recheck the null space for λ₂.; mistake `{lambda1,lambda2,lambda3}`, scores 0, hint: The three eigenvalues must be distinct. Recheck the roots of the characteristic polynomial.
Part 5: mistake `ans3*ans4`, scores 0.33, hint: Test your value: multiply A by the eigenvector and compare with λ times that eigenvector. Here they disagree, so this is not the eigenvalue paired with that vector.; mistake `ans5*ans6`, scores 0.33, hint: Test your value: multiply A by the eigenvector and compare with λ times that eigenvector. Here they disagree, so this is not the eigenvalue paired with that vector.; mistake `{lambda1,lambda2,lambda3}`, scores 0, hint: The three eigenvalues must be distinct. Recheck the roots of the characteristic polynomial.
Part 6: mistake `ans3*ans4`, scores 0.33, hint: Test your vector: it must satisfy A times v equals λ times v for the eigenvalue λ₃. Here it does not, so recheck the null space for λ₃.; mistake `ans5*ans6`, scores 0.33, hint: Test your vector: it must satisfy A times v equals λ times v for the eigenvalue λ₃. Here it does not, so recheck the null space for λ₃.; mistake `{lambda1,lambda2,lambda3}`, scores 0, hint: The three eigenvalues must be distinct. Recheck the roots of the characteristic polynomial.
Marking: penalty 0.1; partial credit for named mistakes; follow-through
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: eigenvalues from the characteristic polynomial; eigenvectors for each eigenvalue; orthogonality of eigenvectors of a symmetric matrix; normalising vectors to form an orthogonal matrix; orthogonal diagonalisation PᵀAP = D, eigenvalues, eigenvectors, symmetric matrix, orthogonal diagonalisation, orthogonal matrix P, diagonal matrix D, PᵀAP, characteristic polynomial, unit eigenvectors
