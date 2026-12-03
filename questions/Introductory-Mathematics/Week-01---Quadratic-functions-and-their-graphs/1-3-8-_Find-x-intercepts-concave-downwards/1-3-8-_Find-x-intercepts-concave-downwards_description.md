GOAL: Find the x-intercepts of a downward-opening quadratic given in expanded form, and say whether its graph is concave up or down.
DESCRIPTION: The student is given y = -x^2 + ... (the expansion of -(x-aa)(x-bb)) and enters (1) the x-intercepts as a list of equations, or `none`, in an algebraic box (`ans1`), and (2) concave upwards or downwards from a dropdown (`ans2`).
STRUCTURE: Two independent parts, each with its own PRT (`prt1`, `prt2`).
RANDOMIZATION: `aa` and `bb` are integers in 1..10, independently, so the roots aa and bb are both positive and can coincide (a repeated root). The answer to the second part is always concave downwards.
ANSWER TESTS: `prt1` compares setify of `ans1` with setify of `ta1` = solve(quad,x), so the order is free and a repeated root typed twice still matches; `prt2` checks the dropdown choice `b` (concave downwards).
FEEDBACK: No targeted feedback. The worked solution factorises, gives the roots aa and bb, and notes the negative x^2 coefficient means concave downwards.
KEYWORDS: x-intercepts, roots of a quadratic, factorising, repeated root, concave down, leading coefficient, parabola, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
