GOAL: Integrate a difference of two fractional powers of x term by term, using linearity.
DESCRIPTION: The student integrates x^(1/a) − x^(−1/b) with respect to x (a from 2 to 5, b from 3 to 6) and enters the antiderivative plus a constant in one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is 1/2, 1/3, 1/4 or 1/5; `rdm2` is −1/3, −1/4, −1/5 or −1/6. The variable is x.
ANSWER TESTS: The key is the sum of the two power-rule antiderivatives plus c. Node 0 uses the Int test with respect to x, so any correct antiderivative with any constant scores 1.
FEEDBACK: If the derivative of the answer equals the sum x^(1/a) + x^(−1/b) (the feedback variable `q`), the student is told a minus sign was lost in the integrand (score 0). The worked solution splits the integral into two, integrates each by the power rule and adds c.
KEYWORDS: integration, linearity of integration, sum and difference rule, power rule, fractional powers, negative powers, indefinite integral, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
