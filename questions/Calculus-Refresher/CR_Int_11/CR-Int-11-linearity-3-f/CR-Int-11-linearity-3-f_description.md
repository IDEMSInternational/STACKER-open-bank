GOAL: Split a quotient of exponentials into a difference of single exponentials using the index laws, then integrate it.
DESCRIPTION: The student is asked to simplify and integrate (e^(a·x) − e^((a−1)x))/e^(r·x) with respect to x (a from 3 to 7, r is 1 or 2), and types the antiderivative plus a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is an integer from 3 to 7, `rdm2` is `rdm1` − 1, and `rdm3` is 1 or 2. The variable is x.
ANSWER TESTS: The key is the antiderivative of e^((a−r)x) − e^((a−1−r)x) plus c (one term becomes x when a − 1 = r). Node 0 compares the answer with the key plus c by algebraic equivalence.
FEEDBACK: No mistakes are recognised: any other answer scores 0 without a hint. The worked solution divides each term by the denominator, simplifies with the index laws, splits the integral and integrates.
KEYWORDS: integration, linearity of integration, exponential functions, index laws, laws of exponents, dividing exponentials, indefinite integral, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
