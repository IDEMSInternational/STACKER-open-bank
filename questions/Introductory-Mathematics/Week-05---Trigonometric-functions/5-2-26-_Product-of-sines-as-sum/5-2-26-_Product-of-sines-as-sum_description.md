GOAL: Write a product sin(ax)cos(bx) as a sum of two sines with the product-to-sum identity.
DESCRIPTION: The student is shown sin(a1 x)cos(b1 x) with integers in place of a1 and b1 and types it as a sum or difference of two sines in one algebraic box.
STRUCTURE: One part, one box `ans1`, one tree `prt1` with two nodes.
RANDOMIZATION: `b1` is an integer from 2 to 5; `a1` is `b1` plus 1 to 4; `A1` = a1+b1 and `B1` = a1−b1, from 1 to 4.
ANSWER TESTS: The answer `ta1` is (sin(A1 x) + sin(B1 x))/2. The first node checks algebraic equivalence; the second replaces sin(A1 x) and sin(B1 x) by placeholders (`ans1_aa`, `ans1_ab`) and compares with `ta1_ab`, so the answer must be built from those two sines.
FEEDBACK: An equivalent answer in another form (the product typed back) scores 0 with a message that it can be simplified; a non-equivalent answer scores 0 with no message. Penalty 0.1. The worked solution quotes the sum-to-product identity and reads off A and B, without writing the final answer.
KEYWORDS: product-to-sum identity, sum-to-product, sine times cosine, sum of sines, trigonometric identities, introductory mathematics, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
