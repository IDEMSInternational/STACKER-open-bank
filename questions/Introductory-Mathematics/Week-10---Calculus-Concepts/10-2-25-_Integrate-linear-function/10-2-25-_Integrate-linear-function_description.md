GOAL: Find a quadratic from its derivative and one point on its graph.
DESCRIPTION: The student is told f(x) = αx^2 + βx + γ has derivative m·x + c and passes through a given point, and enters α, β and γ in three algebraic boxes (`ans1`, `ans2`, `ans3`). Three parts.
STRUCTURE: Three parts with their own trees (`prt1` to `prt3`); α and β come from matching coefficients, and γ uses them with the point.
RANDOMIZATION: `A` is an integer 2 to 6; `B` an integer 1 to 10; `m` an even integer 4 to 20; `c` an integer 2 to 4.
ANSWER TESTS: Each box is compared by AlgEquiv: α = m/2, β = c, γ = B - (m/2)·A^2 - c·A; 1 or 0 each.
FEEDBACK: No specific mistakes are recognised. The worked solution compares 2αx + β with the given derivative, then substitutes the point to find γ.
KEYWORDS: antiderivative, integrating a linear function, equating coefficients, initial condition, quadratic, introductory calculus, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
