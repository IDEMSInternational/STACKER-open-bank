GOAL: Expand a product of exponentials using the index laws, then integrate the result term by term.
DESCRIPTION: The student is asked to simplify and integrate e^(b·x)·(e^(a·x) − e^(−a·x)) with respect to x (a is 1 or 2, b from 2 to 5), and types the antiderivative plus a constant into one algebraic box `ans1`. One part.
STRUCTURE: A single part marked by the PRT `Result`.
RANDOMIZATION: `rdm1` is 1 or 2; `rdm2` is an integer from 2 to 5. The variable is x.
ANSWER TESTS: The key is e^((a+b)x)/(a+b) − e^((b−a)x)/(b−a) + c (when a = b = 2 the second term is x). Node 0 compares the answer with the key plus c by algebraic equivalence.
FEEDBACK: No mistakes are recognised: any other answer scores 0 without a hint. The worked solution distributes, combines the exponentials with the index laws, splits the integral and integrates each term.
KEYWORDS: integration, linearity of integration, exponential functions, index laws, laws of exponents, distributive law, indefinite integral, constant of integration, calculus refresher, first-year calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
