GOAL: Integrate k x - k/x term by term, using linearity and the integral of 1/x.
DESCRIPTION: The student integrates rdm x - rdm/x with respect to x and enters the antiderivative, with a constant of integration, in one algebraic box `ans1`.
STRUCTURE: One part, PRT `Result` with two nodes.
RANDOMIZATION: `rdm` is an integer from 2 to 5.
ANSWER TESTS: Node 0 uses the Int answer test against rdm x^2/2 - rdm log(x) + c, which accepts any antiderivative with an arbitrary constant. Node 1 checks whether the derivative of `ans1` equals rdm x + rdm/x.
FEEDBACK: A wrong answer is shown the correct integral at once; an answer whose derivative is rdm x + rdm/x is told a minus sign was lost (score 0). The worked solution splits the integral by linearity and integrates each term. Penalty 0.1.
KEYWORDS: indefinite integral, antiderivative, linearity of integration, integral of 1/x, natural logarithm, constant of integration, first-year calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
