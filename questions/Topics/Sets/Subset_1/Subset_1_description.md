GOAL: Give a proper subset of a finite set.
DESCRIPTION: A set A of odd integers is listed; the student enters a set B with B a proper subset of A, in the algebraic box `ans1`.
STRUCTURE: One part, one box with many correct answers.
RANDOMIZATION: `a` from 3 to 7; A is -1, 1, 3, ..., 2a - 3. The model answer `subsetofA` is the primes in A.
ANSWER TESTS: Node 0 rejects the empty set; node 1 checks that `ans1` is a subset of `setA`; node 2 rejects A itself. Any other subset scores 1.
FEEDBACK: Messages for the empty set, for an answer that is not a subset, and for the whole set A; a proper subset is praised. The worked solution says to remove one or more elements and gives the primes of A as an example.
KEYWORDS: subset, proper subset, sets, set notation, empty set, set theory, discrete mathematics, first-year university, secondary school

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
