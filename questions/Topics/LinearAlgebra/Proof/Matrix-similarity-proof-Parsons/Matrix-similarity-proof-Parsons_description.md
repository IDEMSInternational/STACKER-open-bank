GOAL: The student practises proving that if A and B are similar and A cubed is the identity then B cubed is the identity, by ordering proof lines.
DESCRIPTION: A demonstration of the Parsons (drag-and-drop proof) input: the student drags shuffled proof lines into order, leaving out the ones not needed. Twelve lines are offered, four of them distractors (a conclusion about A, a hypothesis about B, a definition with P transpose, an appeal to commutativity). One input `ans1` (parsons).
STRUCTURE: One part, one PRT `prt1` with three nodes.
RANDOMIZATION: The order of the proof lines is shuffled.
ANSWER TESTS: The prooflib contrib library compares the student's order with a list of accepted proofs (with or without the opening hypothesis, with or without the line invoking A cubed = I, and with that line in two positions) and counts the edit distance. Distance 0 scores 1; otherwise the score is (4 - distance)/4.
FEEDBACK: Not starting with the hypothesis line triggers a message; a mismatch shows the prooflib display of what is wrong. Using the commutativity line triggers an explanation that associativity, not commutativity, is what is used. Penalty 0.1. The worked solution shows the full proof and the associativity expansion.
KEYWORDS: similar matrices, matrix similarity, Parsons problem, proof ordering, matrix powers, associativity, identity matrix, linear algebra proof, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
