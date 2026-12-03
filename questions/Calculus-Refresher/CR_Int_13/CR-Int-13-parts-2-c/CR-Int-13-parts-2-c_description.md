GOAL: Evaluate a definite integral of a multiple of t·e^(k·t) using linearity and integration by parts.
DESCRIPTION: The student evaluates the integral of a·t·e^(k·t) (a from 2 to 6, k is −2 or −3) from a lower limit −1 or −2 to an upper limit 1 or 2, and types the exact value into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` (a) is from 2 to 6, `rdm2` (k) is −2 or −3, `rdm3` (upper limit) is 1 or 2 and `rdm4` (lower limit) is −1 or −2. The variable `v` is t.
ANSWER TESTS: The key is the exact value of the integral from `rdm4` to `rdm3`; the answer must be algebraically equivalent to it. The word int is forbidden.
FEEDBACK: If the answer's derivative is the integrand, the student is told the antiderivative is right but has not been evaluated (score 0). The worked solution takes `rdm1` outside, integrates t·e^(kt) by parts and writes F(upper) − F(lower), but stops before the final simplified number.
KEYWORDS: integration by parts, definite integral, exponential functions, linearity of integration, t e^t, antiderivative, limits of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
