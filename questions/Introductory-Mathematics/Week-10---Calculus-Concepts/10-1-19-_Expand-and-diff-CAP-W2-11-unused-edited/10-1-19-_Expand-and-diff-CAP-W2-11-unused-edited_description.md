GOAL: Expand a product of two sums of powers of x (including negative powers) and differentiate the result term by term.
DESCRIPTION: The student sees f(x) = (r1·x + r2/x)(r3/x^2 + x), is told to expand it and differentiate, and enters f'(x) in one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input `ans1` and one tree, `Result`.
RANDOMIZATION: `rdm1` is 2 or 3, `rdm2` is -2 or -3, `rdm3` is an integer 1 to 5; the shape of the function is fixed.
ANSWER TESTS: `Result` uses the Diff answer test against diff(q, x), the derivative of the expanded function; any equivalent expression scores 1. The input requires fractions in lowest terms and refuses floats.
FEEDBACK: No specific mistakes are recognised; the Diff test can only add its own note when an answer looks integrated rather than differentiated. The worked solution shows the expansion, then differentiates each power: 2·rdm1·x - rdm1·rdm3/x^2 - 3·rdm2·rdm3/x^4.
KEYWORDS: differentiation, power rule, negative powers, expanding brackets, derivative of 1/x, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
