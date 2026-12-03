GOAL: Rearrange the double-angle formulae for cosine to write cos²A and sin²A in terms of cos 2A.
DESCRIPTION: Given cos 2A = 2cos²A − 1 and cos 2A = 1 − 2sin²A, the student types cos²A (part a) and sin²A (part b) in terms of cos(2A), one algebraic box each.
STRUCTURE: Two independent parts, boxes `ans1` and `ans2`, trees `prt1` and `prt2`, each with two nodes.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Part a: `ta1` = (1+cos 2A)/2; part b: `ta2` = (1−cos 2A)/2. Each first node checks algebraic equivalence; each second node replaces cos(2*A) by a placeholder (`ans1_aa`, `ans2_aa`) and compares with `ta1_aa` or `ta2_aa`, so the answer must use cos 2A.
FEEDBACK: An equivalent answer not written with cos 2A (for example cos(A)^2 typed back) scores 0 with a message that it can be simplified; a non-equivalent one scores 0 with no message. Penalty 0.1. The worked solution rearranges each identity.
KEYWORDS: double-angle formulae, power reduction, cos squared, sin squared, cos 2A, trigonometric identities, rearranging formulae, introductory mathematics, secondary school

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
