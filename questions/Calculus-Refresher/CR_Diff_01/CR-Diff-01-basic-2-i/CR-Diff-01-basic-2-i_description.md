GOAL: Differentiate cos(k v), with k a multiple of pi and v a random letter, using the chain rule.
DESCRIPTION: A one-part calculus refresher exercise. The student sees cos(n pi v), n from 3 to 8, where the variable is x, z or t, and types the derivative with respect to that variable into one algebraic box `ans1`; the expected answer is -n pi sin(n pi v).
STRUCTURE: One part, one input `ans1`, one PRT `Result` with four nodes.
RANDOMIZATION: `v` is drawn from x, z, t; `rdm` = (rand(6)+3)*pi, so 3pi to 8pi.
ANSWER TESTS: Node 0 uses the Diff test against diff(`p`,`v`) with variable `v`; any equivalent form scores 1.
FEEDBACK: Score 0 with feedback for: the answer without the factor (node 1); the opposite sign, as if cosine differentiated to sine (node 2); the factor kept but the argument reduced to the bare variable (node 3). The worked solution states the rule for cosine and gives the result. Penalty 0.1.
KEYWORDS: differentiation, derivative of cosine, chain rule, trigonometric functions, calculus refresher, first-year university calculus

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
