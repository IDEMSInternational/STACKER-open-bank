GOAL: Read off the size of a matrix as its number of rows by its number of columns.
DESCRIPTION: The student sees one matrix and fills two small boxes either side of a times sign: the number of rows in `ans1` and the number of columns in `ans2`. Both are plain integers.
STRUCTURE: One part with two boxes, marked by a single tree `prt1` that checks rows and then columns independently.
RANDOMIZATION: The matrix `mat` is picked from ten fixed matrices (`aa` to `jj`), with sizes from 1 by 3 up to 3 by 6. Two pairs of them are identical (`dd` and `ff`, `ee` and `gg`), so there are eight distinct matrices.
ANSWER TESTS: `ans1` against `ta1` (rows) and `ans2` against `ta2` (columns), both by algebraic equivalence; each correct box is worth half of the mark.
FEEDBACK: No mistake is named and no hint is given; a swapped rows and columns answer simply scores 0 for each wrong box. The worked solution states the counts of rows and columns and the size.
KEYWORDS: matrix size, dimensions of a matrix, order of a matrix, rows and columns, m by n, introductory linear algebra, Introductory Mathematics week 7

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
