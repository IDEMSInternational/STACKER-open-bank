GOAL: Apply the power of a power law, (c^a)^b = c^(ab), with exponents that involve letters.
DESCRIPTION: The student sees a power of c raised to another power, with exponents such as 2y and 3z, and enters it as a single power of c in one algebraic box `ans`. One part.
STRUCTURE: A single part with one input and `prt1`, a two-node tree with feedback variables that assume c > 0.
RANDOMIZATION: `a` is a whole number from 1 to 4 times y and `b` is a whole number from 1 to 4 times z, drawn independently.
ANSWER TESTS: Node 0 compares `ans` with `ta` = c^(ab) by EqualComAss for full marks. Node 1 appears to test algebraic equivalence with `ta` under the assumption c > 0, catching an answer left as a power of a power.
FEEDBACK: An equivalent answer not written as one power of c scores 0 with a message asking for the form c^x with x a function of y and z. The general feedback states the power of a power rule and gives the result. Penalty 0.1.
KEYWORDS: laws of indices, index laws, power of a power, exponents, multiplying exponents, simplifying algebraic expressions, algebra refresher, pre-university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
