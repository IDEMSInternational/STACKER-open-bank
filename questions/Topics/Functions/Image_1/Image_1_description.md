GOAL: The student practises finding the image (range) of a quadratic by completing the square and writing it as an inequality in y.
DESCRIPTION: The student sees f(x) = x^2 + bx + c (an expanded shifted square) and types its image as an inequality such as y >= m in one algebraic box `ans1`. One part.
STRUCTURE: A single part, marked by the PRT `Result`: an equivalence check, then a form check.
RANDOMIZATION: `n1` is an integer from 1 to 4 (the horizontal shift) and `n2` from -9 to 9 (the minimum value). The key is y >= `n2`.
ANSWER TESTS: Node 0 checks algebraic equivalence with y >= `n2` (score 0, quiet); if equivalent, node 1 checks EqualComAss, giving full marks only for the form with y on the left.
FEEDBACK: An equivalent answer written with y on the right gets 0 and the message that it is the wrong way round. Other wrong answers get 0 with no message. The worked solution completes the square and states the image.
KEYWORDS: image of a function, range, quadratic function, completing the square, vertex, minimum value, inequality, functions, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
