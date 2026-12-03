GOAL: Integrate tan(z) sec^2(z) by parts, solving for the repeated integral.
DESCRIPTION: The student finds the integral of tan(z) sec^2(z) with respect to z and types the antiderivative with a constant into one algebraic box (`ans1`).
STRUCTURE: One part, one input, one PRT (`Result`) with a single node.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Int test with respect to z against int(`p`,`v`)+c; tan^2(z)/2, sec^2(z)/2 or any form differing by a constant is accepted, and a missing constant is marked wrong.
FEEDBACK: No answer-specific feedback beyond the Int test's messages. The worked solution takes u = tan(z) and dv = sec^2(z) dz, finds the original integral reappearing on the right, and halves to get tan^2(z)/2 plus a constant.
KEYWORDS: integration by parts, tan sec squared, trigonometric integral, recurring integral, substitution, indefinite integral, constant of integration, calculus refresher, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
