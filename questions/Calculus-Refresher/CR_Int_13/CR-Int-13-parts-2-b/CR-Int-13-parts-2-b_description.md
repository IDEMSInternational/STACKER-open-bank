GOAL: Evaluate a definite integral of a multiple of x·e^x using integration by parts.
DESCRIPTION: The student evaluates the integral of a·x·e^x (a from 2 to 6) from a lower limit 0 or 1 to an upper limit 2 to 4, and types the exact value into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm2` (a) is from 2 to 6, `rdm3` (upper limit) from 2 to 4 and `rdm4` (lower limit) is 0 or 1. The variable is x.
ANSWER TESTS: The key is a·(upper − 1)·e^upper − a·(lower − 1)·e^lower; the answer must be algebraically equivalent to it. The word int is forbidden.
FEEDBACK: If the answer's derivative is the integrand, the student is told the antiderivative is right but has not been evaluated (score 0). The worked solution integrates by parts with u = a·x and dv = e^x dx, then evaluates F at the limits.
KEYWORDS: integration by parts, definite integral, exponential functions, x e^x, antiderivative, limits of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
