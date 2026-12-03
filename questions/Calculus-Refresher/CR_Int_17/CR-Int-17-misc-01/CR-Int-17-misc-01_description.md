GOAL: Integrate a power of a linear expression by substitution.
DESCRIPTION: The student sees the integral of (ax + b)^n with respect to x and enters its antiderivative with the constant c. One part with one algebraic box, `ans1`.
STRUCTURE: A single part marked by one PRT, `Result`, with two nodes: the first checks correctness, the second only adds a comment.
RANDOMIZATION: `rdm1` 5 to 12 and `rdm2` -1 to -4 (the linear expression), `rdm3` 3 to 6 (the power).
ANSWER TESTS: Node 0 uses the Int test in `v` against `ta`+c, that is (ax+b)^(n+1)/(a(n+1)) + c; a wrong answer or one without the constant scores 0. A correct answer goes on to an Expanded test that scores 1 either way.
FEEDBACK: If the correct answer is fully expanded, the student is told that substitution would have been more efficient than expanding first; full marks still. The worked solution substitutes u = ax + b, rewrites dx, and integrates u^n/a.
KEYWORDS: integration by substitution, reverse chain rule, power of a linear function, power rule, indefinite integral, constant of integration, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
