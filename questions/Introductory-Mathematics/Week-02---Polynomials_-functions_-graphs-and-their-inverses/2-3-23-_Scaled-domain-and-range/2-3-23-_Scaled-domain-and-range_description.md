GOAL: Find the domain and range of g(x) = A f(Bx) from those of f, by transforming the interval endpoints.
DESCRIPTION: f has domain a to b and range c to d (closed intervals); g(x) = A f(Bx) is given. Four algebraic boxes take the lower and upper domain bounds (`ans1`, `ans2`) and the lower and upper range bounds (`ans3`, `ans4`).
STRUCTURE: Two trees: `prt1` marks the domain bounds, `prt2` the range bounds.
RANDOMIZATION: `a` an integer from -10 to 10, not 0, and b = a + `ldom` with `ldom` from 2 to 8 (b not 0); `c` and d = c + `lran` likewise; `A` and `B` integers from 2 to 5.
ANSWER TESTS: AlgEquiv: domain a/B and b/B, range A c and A d.
FEEDBACK: No feedback for wrong bounds. The worked solution divides the domain inequality by B and multiplies the range by A. Penalty 0.1.
KEYWORDS: domain and range, transformations of functions, horizontal scaling, vertical stretch, A f(Bx), intervals, inequalities, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
