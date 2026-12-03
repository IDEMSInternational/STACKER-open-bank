GOAL: A template for a Parsons proof question: arrange the shuffled steps of a pre-written proof into a correct order.
DESCRIPTION: The student is asked to prove the theorem `thm` by dragging shuffled steps into the answer list of a Parsons input. As shipped it loads STACK's sample proof inf-primes.mac, which appears to be the proof that there are infinitely many primes; a commented line offers the harmonic series sample instead. One part, one Parsons box `ans1`.
STRUCTURE: One part, one PRT `prt1` with a single node.
RANDOMIZATION: Only the display order of `proof_steps` is permuted; the proof itself comes fixed from the loaded file.
ANSWER TESTS: `prt1` assesses the decoded answer against every acceptable order of `proof_ans`; distance `pd` equal to 0 scores 1, anything else 0.
FEEDBACK: A wrong answer gets the automatic step assessment display showing misplaced or missing steps. Penalty 0.1. The general feedback shows the model proof, and both versions side by side when exactly two orders are valid.
KEYWORDS: Parsons problem, proof template, proof ordering, drag and drop proof, infinitely many primes, proof by contradiction, STACK proof library, introduction to proof, university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
