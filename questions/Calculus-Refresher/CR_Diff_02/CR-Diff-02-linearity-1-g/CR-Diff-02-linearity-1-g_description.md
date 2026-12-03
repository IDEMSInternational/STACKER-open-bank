GOAL: Differentiate a sum of a power, a tangent and an exponential, each with a constant coefficient, term by term.
DESCRIPTION: A one-part calculus refresher exercise on linearity. The student sees a x^(a+1) + b tan(m x) + c e^(n x) with b and c negative, and types the derivative with respect to x into one algebraic box `ans1`; the expected answer is a(a+1)x^a + b m sec^2(m x) + c n e^(n x).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with a single node.
RANDOMIZATION: `rdm1` = rand(4)+2 (2 to 5) with `rdm4` = `rdm1`+1 as the power; `rdm2` = -(2+rand(5)) (-2 to -6); `rdm3` = -2-rand(2) (-2 or -3); `rdm5` = 5+rand(4) (5 to 8) inside the tangent; `rdm6` = 3+rand(4) (3 to 6) in the exponent; `v` is fixed as x.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1, anything else 0.
FEEDBACK: No specific mistakes are recognised. The worked solution splits the three terms, pulls out each coefficient and differentiates each function with its chain-rule factor. Penalty 0.1.
KEYWORDS: differentiation, linearity, constant multiple rule, power rule, derivative of tangent, exponential function, chain rule, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
