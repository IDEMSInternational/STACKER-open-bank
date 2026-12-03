GOAL: Evaluate a definite integral of cos(k·t) from 0 to a fraction of pi.
DESCRIPTION: The student evaluates the integral of cos(k·t) from 0 to an upper limit that is a fraction of pi divided by k (k from 2 to 5), and types the exact value into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` (k) is an integer from 2 to 5; the upper limit `rdm3` is drawn from pi/(4k), pi/(2k), pi/k, 3pi/(4k) and 2pi/(4k); the lower limit `rdm2` is fixed at 0. The variable `v` is t.
ANSWER TESTS: The key is sin(k·upper)/k, which is 1/(k·sqrt(2)), 1/k or 0; the answer must be algebraically equivalent to it.
FEEDBACK: The negative of the correct value scores 0 with a hint that the limits may be reversed. The worked solution integrates cosine and evaluates at the limits.
KEYWORDS: definite integral, integral of cosine, trigonometric integrals, exact values, pi, antiderivative, limits of integration, fundamental theorem of calculus, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
