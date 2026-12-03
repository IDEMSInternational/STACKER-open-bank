GOAL: Differentiate the tangent of a linear function of x with the chain rule.
DESCRIPTION: The student is asked to differentiate tan(a + b x) with respect to x and types the derivative into one algebraic box `ans1`.
STRUCTURE: One part, one input, one tree `Result`.
RANDOMIZATION: The constants a = `rdm1` and b = `rdm2` are integers from 2 to 8; `rdm3` (2 to 8) is also drawn but only appears in the worked solution.
ANSWER TESTS: The answer b sec^2(a + b x) is checked with the Diff answer test (variable x), so any equivalent form earns full marks.
FEEDBACK: A wrong answer equal to sec^2(a + b x), the outer derivative without the inner factor b, scores 0 with a reminder of the chain rule and that dg/dx was left out; any other wrong answer scores 0 without a message. The worked solution sets g = a + b x and multiplies the outer and inner derivatives. Penalty 0.1.
KEYWORDS: chain rule, derivative of tan, composite function, differentiation, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
