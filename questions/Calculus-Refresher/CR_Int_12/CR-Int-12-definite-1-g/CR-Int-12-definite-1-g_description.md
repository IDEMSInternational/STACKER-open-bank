GOAL: Evaluate a definite integral of a polynomial t^n + b·t over an interval with small integer limits.
DESCRIPTION: The student evaluates the integral of t^n + b·t (n from 2 to 4, b from 3 to 5) from a lower limit of −1, 0 or 1 to an upper limit 2 to 4, and types the exact value into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is from 2 to 4 (power), `rdm4` from 3 to 5 (coefficient), `rdm2` is −1, 0 or 1 (lower limit, 0 being twice as likely) and `rdm3` from 2 to 4 (upper limit). The variable `v` is t.
ANSWER TESTS: The key is the exact value of the integral; the answer must be algebraically equivalent to it.
FEEDBACK: The negative of the correct value scores 0 with a hint that the limits may be reversed. The worked solution finds the antiderivative F and computes F(upper) − F(lower).
KEYWORDS: definite integral, polynomial integration, power rule, antiderivative, limits of integration, fundamental theorem of calculus, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
