GOAL: Integrate a fractional constant times a negative integer power of x, taking the constant outside the integral.
DESCRIPTION: The student integrates (1/k)·x^(−m) with respect to x, where k is from 3 to 9 and m from 2 to 4, and types the antiderivative plus a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is 1/k with k an integer from 3 to 9; `rdm2` is −2, −3 or −4 (the power). The variable is x.
ANSWER TESTS: The key is (1/k)·x^(1−m)/(1−m) + c. Node 0 uses the Int test with respect to x, so any equivalent antiderivative with any constant scores 1.
FEEDBACK: If the derivative of the answer is minus the integrand, the student is told a minus sign was lost (score 0). The worked solution takes the constant out, applies the power rule and adds c.
KEYWORDS: integration, linearity of integration, constant multiple rule, power rule, negative powers, indefinite integral, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
