GOAL (non-negotiable): Find a basis for each of the three fundamental subspaces (row, column, null space) of a matrix, starting from a random matrix whose reduced row echelon form is given.
Kind of task: calculate
What the course has taught: row space, column space, null space, reduced row echelon form, pivot columns, rank-nullity theorem, linear independence, basis of a subspace
Source: Topics/LinearAlgebra/Vector-Spaces/Find-bases-for-subspaces-of-matrix.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) basis for the column space of A, as a set of column vectors
(2) basis for the null space of A, as a set of column vectors
(3) basis for the row space of A, as a set of column vectors
RANDOMIZATION (negotiable): - AA_rref: rand([ matrix([1,0,rv(),rv()],[0,1,rv(),rv()],[0,0,0,0]), matrix([1,rv(),0,rv()],[0,0,1,rv()],[0,0,0,0]), matrix([1,rv(),rv(),0],[0,0,0,1],[0,0,0,0]), matrix([1,rv(),rv(),rv()],[0,0,0,0],[0,0,0,0]), matrix([0,1,rv(),rv()],[0,0,0,0],[0,0,0,0]) ])
- AA: rowop(AA,r2,r3,rand([-2,-1,1,2]))
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: has the property: check_form and not(check_row_vecs); right answer setify(map(lambda([ex],apply(c,scale_nicely(list_matrix_entries(ex)))),args(columnspace(AA))))
Part 2: algebraic answer box; counts as right: has the property: check_form and not(check_row_vecs); right answer setify(map(lambda([ex],apply(c,scale_nicely(list_matrix_entries(ex)))),args(nullspace(AA))))
Part 3: algebraic answer box; counts as right: has the property: check_form and not(check_row_vecs); right answer setify(map(lambda([ex],apply(c,scale_nicely(list_matrix_entries(ex)))),args(rowspace(AA))))
FEEDBACK (negotiable): Marking: penalty 0.5
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: row space, column space, null space, reduced row echelon form, pivot columns, rank-nullity theorem, linear independence, basis of a subspace, row space, column space, null space, basis, subspace, RREF, pivot columns, rank nullity, fundamental subspaces, matrix, linear algebra
