GOAL: Add two fractions whose denominators are linear expressions in one variable, giving one fraction in lowest terms.
DESCRIPTION: The student sees a sum such as 3/(2x+1) + 4/(x-2), with whole-number numerators and linear denominators, and must give a single fraction in lowest terms. One part, one algebraic box `ans`; a factored or expanded denominator is accepted.
STRUCTURE: One part: one input and one tree `prt1`.
RANDOMIZATION: `v` is one of x, y, z, t. `a` and `b` are 1 to 5. `c` is (1 to 4) times `v` plus 0 to 5; `d` is (1 to 4) times `v` minus 0 to 5.
ANSWER TESTS: The answer `ta` is ratsimp(a/c+b/d); `fta` is its factored form. Node 0 of `prt1` uses STACK's SingleFrac test against `fta`: any single fraction equivalent to the answer earns full marks, whether the denominator is expanded or left as a product. Nothing checks lowest terms, so an unreduced single fraction also earns full marks.
FEEDBACK: Adding numerators and denominators separately, (a+b)/(c+d), scores 0 with a reminder of the rule a/c + b/d = (ad+bc)/(cd). Other answers score 0 with the automatic feedback of the SingleFrac test. The worked solution uses the product of the denominators as common denominator and shows the factored result. Penalty 0.1.
KEYWORDS: algebraic fractions, adding fractions, linear denominators, common denominator, cross multiplication, single fraction, lowest terms, rational expressions, algebra refresher, secondary school algebra

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
