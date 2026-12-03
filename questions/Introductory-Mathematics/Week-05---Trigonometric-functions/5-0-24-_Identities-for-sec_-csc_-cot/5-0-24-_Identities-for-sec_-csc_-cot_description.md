GOAL: Derive cosec^2 = 1 + cot^2 and sec^2 = 1 + tan^2 from the Pythagorean identity.
DESCRIPTION: The student divides sin^2 + cos^2 = 1 by sin^2 and by cos^2 and writes cosec^2 theta in terms of cot theta and sec^2 theta in terms of tan theta. Two algebraic boxes.
STRUCTURE: Two independent parts, inputs `ans1` and `ans2`, PRTs `prt1` and `prt2`, each with two nodes.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Node 0 checks algebraic equivalence with 1 + cot(theta)^2 (or 1 + tan(theta)^2); an inequivalent answer scores 0. An equivalent answer goes to node 1, EqualComAss against the same key: full mark up to order, otherwise 0.
FEEDBACK: An equivalent answer in another form (for example 1/sin(theta)^2) scores 0 with a note that it is correct but a simpler identity exists. The worked solution divides each term of the identity through and reads off the result. Penalty 0.1.
KEYWORDS: Pythagorean identities, cosecant, secant, cotangent, reciprocal trigonometric functions, deriving identities, introductory university mathematics, first-year trigonometry

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
