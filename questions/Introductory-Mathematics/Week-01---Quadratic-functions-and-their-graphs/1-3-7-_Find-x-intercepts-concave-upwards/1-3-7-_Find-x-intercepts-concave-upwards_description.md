GOAL: Find the x-intercepts of a quadratic given in expanded form, and say whether its graph is concave up or down.
DESCRIPTION: The student is given y = x^2 + ... (the expansion of (x+aa)(x-bb)) and enters (1) the x-intercepts as a list of equations, or `none`, in an algebraic box (`ans1`), and (2) concave upwards or downwards from a dropdown (`ans2`).
STRUCTURE: Two independent parts, each with its own PRT (`prt1`, `prt2`).
RANDOMIZATION: `aa` and `bb` are integers in 1..10, so the roots are -aa and bb (always distinct, one negative and one positive). The leading coefficient is always 1, so the answer to the second part is always concave upwards.
ANSWER TESTS: `prt1` compares setify of `ans1` with setify of `ta1` = solve(quad), that is [x=-aa, x=bb], so the order is free; `prt2` checks the dropdown choice `a` (concave upwards).
FEEDBACK: No targeted feedback. The worked solution factorises the quadratic, gives the two roots, and notes the positive x^2 coefficient means concave upwards.
KEYWORDS: x-intercepts, roots of a quadratic, factorising, solving quadratic equations, concave up, concave down, leading coefficient, parabola, quadratic functions, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
