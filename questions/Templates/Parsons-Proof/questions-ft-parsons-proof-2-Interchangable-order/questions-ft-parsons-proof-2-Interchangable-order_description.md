GOAL: Order the steps of a proof that n is odd if and only if n^2 is odd, where the two directions may come in either order.
DESCRIPTION: The second example of the Parsons proof series. For n a natural number, the student builds the proof from eleven shuffled steps: the direct half (n = 2m+1, so n^2 = 2(2m^2+2m)+1 is odd) and the contrapositive half (n not odd, so n = 2m and n^2 = 2(2m^2) is even). One part, one Parsons box `ans1`.
STRUCTURE: One part. The teacher's answer `ta` is an iff of two sub-proofs whose order is interchangeable.
RANDOMIZATION: Only the display order of `proof_steps` is shuffled.
ANSWER TESTS: `prt1` computes `check`, whether the decoded answer is one of the flattened acceptable proofs in `tas` (both orders of the halves); true scores 1, otherwise 0.
FEEDBACK: No feedback on wrong answers. Penalty 0.1. The general feedback shows the proof with its structure, then both valid orders side by side.
KEYWORDS: Parsons problem, proof ordering, if and only if, biconditional proof, contrapositive, odd and even integers, parity, interchangeable order, introduction to proof, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
