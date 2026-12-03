GOAL: Integrate a cubic divided by a squared linear term by substituting R = x + n1 and integrating term by term.
DESCRIPTION: The student evaluates the indefinite integral of `f` = `p`/(x + n1)^2, with `p` a monic cubic, and types the antiderivative with a constant in one algebraic box `ans1`. The answer contains a quadratic part, a multiple of ln(abs(x + n1)) and a multiple of 1/(x + n1).
STRUCTURE: One part, one input, one PRT `Result`.
RANDOMIZATION: `n1` is an integer from 1 to 3; `n2` (1 or 2) sets one common sign for the lower coefficients of `p`, whose x^2, x and constant coefficients are each drawn from 1 to 5.
ANSWER TESTS: Node 0 uses the Int test against `correctanswer` with respect to x: 1. Node 1 checks algebraic equivalence with `correctanswer2`, the same antiderivative written in powers of x + n1: 1. Node 2 (quiet) checks that the derivative of the answer equals `f`: 0. Node 3 checks whether the answer is the derivative of `f`: 0.
FEEDBACK: An answer with the right derivative that fails the Int test (no constant, or ln without the absolute value) is asked whether it forgot the constant or mishandled the integral of 1/f(x). No other messages. The worked solution substitutes R, expands the numerator and integrates.
KEYWORDS: indefinite integral, rational function, substitution, squared linear denominator, logarithm, constant of integration, calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
