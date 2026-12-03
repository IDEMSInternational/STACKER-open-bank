GOAL: The student practises repairing a proposed basis of a hyperplane in R4 by removing a dependent vector and adding an independent one.
DESCRIPTION: The student sees a hyperplane aw + bx + cy + dz = 0 in R4 and three vectors in it offered as a basis, two of which are multiples of each other. The student enters the vector to remove (`stu_remove`) and a replacement vector (`stu_add`), both as 4x1 matrix inputs. A hint box notes the subspace is 3-dimensional.
STRUCTURE: Two parts with their own PRTs: `prt_remove` (two nodes) and `prt_add` (one node, worth 2).
RANDOMIZATION: The normal coefficients are drawn from -3 to 3 excluding 0, with replacement; three vectors in the hyperplane are found by projecting random small vectors and retrying until they have rank 3; the shown set has two of them and -2 times one of those.
ANSWER TESTS: `prt_remove` checks the vector is one of the three shown and that the remaining two have rank 2, so either of the dependent pair is accepted. `prt_add` checks the kept two vectors plus the new one span the hyperplane.
FEEDBACK: Removing a vector not in the set, removing the wrong one, an added vector not in the hyperplane, and an added vector that is dependent each get a message. Penalty 0.5. No worked solution.
KEYWORDS: basis, hyperplane, R4, linear independence, linearly dependent vectors, rank, subspace, dimension, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
