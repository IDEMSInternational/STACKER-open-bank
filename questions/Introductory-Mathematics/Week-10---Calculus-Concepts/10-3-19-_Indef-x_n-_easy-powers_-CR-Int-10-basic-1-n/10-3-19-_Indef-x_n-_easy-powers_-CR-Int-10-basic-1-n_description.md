GOAL: Find the indefinite integral of x^n, including the constant of integration.
DESCRIPTION: The student completes the integral of x^n dx by typing the general antiderivative, with a constant, into one algebraic box `ans1`. One part.
STRUCTURE: A single part with one input and the PRT `Result` of two nodes.
RANDOMIZATION: The power `rdm` is one of the integers 2 to 12.
ANSWER TESTS: The right answer is x^(n+1)/(n+1) + c. Node 0 uses the Int answer test with respect to x, which accepts any correct antiderivative and requires an arbitrary constant, giving its own feedback when the constant is missing.
FEEDBACK: Node 1 differentiates the student's answer; if that gives (n+1) x^n (the student wrote x^(n+1) without dividing), it scores 0 and says the (n+1) in the denominator has been lost. A missing constant is caught by the Int test's built-in message. The worked solution checks the antiderivative by differentiation and adds +C. Penalty 0.1.
KEYWORDS: indefinite integral, antiderivative, power rule for integration, constant of integration, integrating x^n, calculus, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
