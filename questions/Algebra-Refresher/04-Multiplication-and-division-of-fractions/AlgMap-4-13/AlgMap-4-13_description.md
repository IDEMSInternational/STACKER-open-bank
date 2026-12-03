GOAL: The student practises writing a linear expression plus an algebraic fraction as one single fraction.
DESCRIPTION: The student sees Ax + B + C/(x+1) and enters it as a single algebraic fraction over x + 1 in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1` of one node.
RANDOMIZATION: `A` is drawn from 2 to 5, `B` and `C` from 1 to 4, and `D` is x + 1.
ANSWER TESTS: The answer `ta` is the factored numerator over x + 1. The node uses SingleFrac, which accepts any single fraction equal to it, factored or expanded.
FEEDBACK: No specific mistakes are recognised: the original sum or a wrong value gets 0 with no message. The worked solution writes each term over the common denominator, then expands and collects the numerator. Penalty 0.1.
KEYWORDS: algebraic fractions, single fraction, common denominator, rational expressions, expanding brackets, collecting like terms, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
