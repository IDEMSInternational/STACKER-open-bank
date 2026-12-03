GOAL: Derive the subtraction formula tan(A−B) = (tan A − tan B)/(1 + tan A tan B) from those for sine and cosine.
DESCRIPTION: Given the identities for sin(A−B) and cos(A−B), the student types tan(A−B) as an expression in tan A and tan B in one algebraic box; sin and cos are forbidden words.
STRUCTURE: One part, one box `ans1`, one tree `prt1` with two nodes.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: The answer `ta` is (tan A − tan B)/(1 + tan A tan B). The first node checks algebraic equivalence; the second replaces tan(A) and tan(B) by placeholders (`ans1_aa`, `ans1_ab`) and compares with `ta_ab`, so full marks need an expression in tan A and tan B only.
FEEDBACK: An equivalent answer not built from tan A and tan B (for example tan(A−B) itself) scores 0 with a message that it can be simplified; a correct one gets Well done; a non-equivalent one scores 0 with no message. Penalty 0.1. The worked solution divides top and bottom by cos A cos B.
KEYWORDS: compound angle formulae, tangent subtraction formula, tan(A-B), trigonometric identities, sine and cosine difference formulas, introductory mathematics, secondary school

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
