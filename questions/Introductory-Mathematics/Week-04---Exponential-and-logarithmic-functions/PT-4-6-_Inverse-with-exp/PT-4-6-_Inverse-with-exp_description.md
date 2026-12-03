GOAL: The student finds the inverse of f(x) = a e^x / (1 + b e^x) by solving for e^x and taking a logarithm.
DESCRIPTION: One part. The student enters f^(-1)(x) in one algebraic box (`ans1`); the answer is ln(x/(a - bx)). Decimals are refused.
STRUCTURE: A single box marked by `prt1`, whose three nodes are successive attempts to recognise an equivalent form.
RANDOMIZATION: `a` and `b` are integers 2 to 6; `c` is 1. The key `ta1` is ln(x/(`a`-`b`x)).
ANSWER TESTS: Node 0: algebraic equivalence with `ta1`. Node 1: exp of the answer equivalent to exp of `ta1`. Node 2: the difference from `ta1`, expanded and contracted as logs, equals 0. Any of the three gives full marks.
FEEDBACK: No feedback text. The worked solution multiplies out, isolates e^x, takes logs, then swaps x and y.
KEYWORDS: inverse functions, exponential function, natural logarithm, rearranging formulas, laws of logarithms, introductory university mathematics, pre-calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
