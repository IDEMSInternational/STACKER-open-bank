GOAL: The student practises proving that the set of all vectors Ax, for a fixed real n x n matrix A, is a subspace, by ordering proof lines.
DESCRIPTION: A demonstration of the Parsons input graded against a dependency graph: the student drags shuffled lines into a proof of closure under addition and scalar multiplication, leaving out two distractors (a reversed relation between x and b, and closure under multiplication). One input `ans1` (parsons).
STRUCTURE: One part, one PRT `prt1` with a single node.
RANDOMIZATION: The order of the proof lines is shuffled.
ANSWER TESTS: prooflib checks the student's order against a directed acyclic graph of which lines must precede which (`tdag`), so the addition and scalar parts may come in either order or interleave; full marks when the list of problems is empty.
FEEDBACK: A wrong order shows prooflib's list of the dependencies broken. Penalty 0.1. The worked solution displays one valid proof.
KEYWORDS: subspace, subspace test, closure under addition, closure under scalar multiplication, column space, range of a matrix, Parsons problem, proof ordering, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
