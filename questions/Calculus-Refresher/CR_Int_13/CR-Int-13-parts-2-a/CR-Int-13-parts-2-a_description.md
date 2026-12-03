GOAL: Evaluate a definite integral of x·cos(k·x) from 0 to a multiple of pi, using integration by parts.
DESCRIPTION: The student evaluates the integral of x·cos(k·x) from 0 to an upper limit that is a fraction of pi divided by k, and types the exact value into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm2` (k) is −2 or −3; the upper limit `rdm3` is drawn from pi/(4k), pi/(2k) (listed twice), pi/k and 2pi/(4k), so it is always negative; the lower limit `rdm4` is 0. The variable is x.
ANSWER TESTS: The key is the exact value of the integral; the answer must be algebraically equivalent to it. The word int is forbidden.
FEEDBACK: If the answer's derivative is the integrand (the antiderivative was given instead of a number), the student is told the answer should be a number (score 0). The worked solution integrates by parts with u = x and dv = cos(kx) dx, then evaluates F at the limits.
KEYWORDS: integration by parts, definite integral, trigonometric integrals, x cos x, exact values, pi, limits of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
