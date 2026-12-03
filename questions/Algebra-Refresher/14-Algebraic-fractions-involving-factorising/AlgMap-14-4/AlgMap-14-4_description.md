GOAL: The student simplifies an algebraic fraction in a and b by factorising numerator and denominator and cancelling the common factor a.
DESCRIPTION: One part. The fraction has numerator cf1·a·b − a^2 and a cubic denominator a^3 + cf2·a^2·b + cf3·a·b^2. The student types the fraction in lowest terms, (cf1·b − a)/(a^2 + cf2·a·b + cf3·b^2) or an equivalent, into one algebraic box `ans`.
STRUCTURE: A single part marked by one tree, `prt1`.
RANDOMIZATION: `cf1`, `cf2` and `cf3` are each an integer from 1 to 4, drawn independently.
ANSWER TESTS: The key `ta` is factor(n/d). `prt1` checks single-fraction form, then lowest terms with lowesttermsp, then algebraic equivalence with `ta`, which alone gives the mark of 1.
FEEDBACK: An answer not written as a single fraction gets a message asking for one, but marking still continues. An answer not in lowest terms gets a message to cancel common factors and scores 0. A wrong single fraction in lowest terms scores 0 with no message. The worked solution factorises both parts and cancels a.
KEYWORDS: algebraic fractions, lowest terms, factorising, common factor, cancelling, two variables, rational expressions, algebra refresher, secondary school, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
