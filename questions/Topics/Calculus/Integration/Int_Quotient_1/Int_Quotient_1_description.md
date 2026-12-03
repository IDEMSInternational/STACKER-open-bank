GOAL: Integrate a quotient of a quadratic by a linear term by first dividing the polynomials, which gives a polynomial part and a logarithm.
DESCRIPTION: The student evaluates the indefinite integral of `f` = `p`/`q`, where `q` = x + n1 and `p` = (x + n1)(x - n2) + n3 is shown expanded, and types the result in one algebraic box `ans1`. The answer is x^2/2 - n2 x + n3 ln(abs(x + n1)) + c.
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 1 to 3, `n2` and `n3` integers from 1 to 9, with no condition.
ANSWER TESTS: Node 0 compares the answer with `correctanswer2` (Maxima's own integral, polynomial part as one fraction) by EqualComAss and gives 0 if they match. Node 1 uses the Int test against `correctanswer` with respect to x: 1. Node 2 checks that the derivative of the answer equals `f`: 0. Node 3 checks whether the answer is the derivative of `f`: 0.
FEEDBACK: A match at node 0 is told the answer is not in the correct form. An answer with the right derivative that fails the Int test (no constant, or ln without the absolute value) is told to consider the integral of 1/f(x). The worked solution divides the polynomials and integrates.
KEYWORDS: indefinite integral, rational function, polynomial division, logarithm, absolute value, constant of integration, calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
