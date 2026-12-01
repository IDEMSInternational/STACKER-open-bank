GOAL (non-negotiable): Find two nonzero 2×2 matrices whose product is the zero matrix, then decide whether two rank-2 matrices can multiply to zero and justify the answer.
Kind of task: construct an example
What the course has taught: matrix multiplication; rank and nullity; dimension theorem; linear dependence of rows or columns; invertible matrices
Source: Topics/LinearAlgebra/Matrix-Calculations/Matrix-Algebra-give-examples.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) give the first factor A of a nonzero pair whose product is the zero matrix.
(2) give the second factor B of the same pair, nonzero, with A·B the zero matrix.
(3) give the first factor C of a second nonzero pair, different from the first pair.
(4) give the second factor D of that second pair, nonzero, with C·D the zero matrix.
(5) give a 2×2 matrix E of rank 2 for the counterexample.
(6) give a 2×2 matrix F of rank 2 so that E·F is the zero matrix.
(7) select whether the statement that no two 2×2 rank-2 matrices have zero product is true or false.
(8) write a proof of the statement if you chose true.
RANDOMIZATION (negotiable): (none)
ANSWER TESTS (negotiable): Part 1: matrix answer box; counts as right: any equivalent form; right answer matrix([1,1],[2,2])
Part 2: matrix answer box; counts as right: any equivalent form; right answer matrix([2,2],[-2,-2])
Part 3: matrix answer box; counts as right: any equivalent form; right answer matrix([1,1],[-1,-1])
Part 4: matrix answer box; counts as right: any equivalent form; right answer matrix([1,1],[-1,-1])
Part 5: matrix answer box; counts as right: any equivalent form; right answer matrix([null,null],[null,null])
Part 6: matrix answer box; counts as right: any equivalent form; right answer matrix([null,null],[null,null])
Part 7: boolean answer box; counts as right: the right option
Part 8: notes answer box; counts as right: ; right answer null
FEEDBACK (negotiable): Part 1: mistake `0`, scores 0, hint: Check the product A·B again; it has to come out as all zeros.; mistake `-1`, scores 0, hint: One of the two matrices is all zeros, so pick a nonzero matrix.
Part 2: mistake `0`, scores 0, hint: The columns of B should sit inside the null space of A, so try again with that in mind.; mistake `-1`, scores 0, hint: One of the two matrices is all zeros, so pick a nonzero matrix.
Part 3: mistake `0`, scores 0, hint: Recompute the product C·D; it does not yet give all zeros.; mistake `-1`, scores 0, hint: Both matrices have rank below 2, so their rows or columns must be dependent in a way that works.; mistake `-2`, scores 0, hint: This pair repeats the one from part 1, so choose a genuinely different pair.
Part 4: mistake `0`, scores 0, hint: Recompute the product C·D; it does not yet give all zeros.; mistake `-1`, scores 0, hint: Both matrices have rank below 2, so their rows or columns must be dependent in a way that works.; mistake `-2`, scores 0, hint: This pair repeats the one from part 1, so choose a genuinely different pair.
Part 5: mistake `0`, scores 0, hint: A product of two rank-2 matrices cannot be zero, so the check fails for this pair.; mistake `-1`, scores 0, hint: A rank-2 2×2 matrix is invertible, so both matrices need rank 2 here.
Part 6: mistake `0`, scores 0, hint: Recompute E·F; it does not yet give all zeros.; mistake `-1`, scores 0, hint: A rank-2 2×2 matrix is invertible, so both matrices need rank 2 here.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: matrix multiplication; rank and nullity; dimension theorem; linear dependence of rows or columns; invertible matrices, zero product matrices, nonzero matrices multiply to zero, zero divisors, rank of matrix, nullity, dimension theorem, invertible matrix, 2x2 matrices
