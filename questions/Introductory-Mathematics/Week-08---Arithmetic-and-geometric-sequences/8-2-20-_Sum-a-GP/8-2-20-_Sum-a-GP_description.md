GOAL (non-negotiable): Add up a fixed number of leading terms of a sequence where each term is a constant multiple of the previous one, starting from the given first term and multiplier, rather than summing infinitely many terms.
Kind of task: calculate
What the course has taught: geometric progression; common ratio; nth term of a GP; partial sum of a GP; sum to infinity; algebraic fractions with powers
Source: Introductory-Mathematics/Week-08---Arithmetic-and-geometric-sequences/8-2-20-(Sum-a-GP).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: total of the leading terms of a multiplicative sequence, where the number of terms is between 4 and 8 and the sequence is given as a list of terms added together
RANDOMIZATION (negotiable): - amagnitude: integer 2..9
- rval: one of 1/2, 1/3, 1/4, 1/5, 2/3, 4/5, 3/5, 2/5
- n: ev((rand(5)+4), simp)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer ev(sumtoinfinity*(1-rval^n), simp)
FEEDBACK (negotiable): mistake `ev(aval/rp1,simp)`, scores 0, hint: Hint: the partial sum uses a(1 − rⁿ)/(1 − r). Dividing a by (1 + r) does not give the sum of the first n terms; check the denominator is 1 − r.; mistake `ev(avalrval/rp1,simp)`, scores 0, hint: Hint: the numerator should contain the factor (1 − rⁿ), not just a·r. Also the denominator should be 1 − r, not 1 + r.; mistake `sumtoinfinity*rval`, scores 0, hint: Hint: this is a·r/(1 − r), which is the sum to infinity multiplied by r. The partial sum needs the factor (1 − rⁿ) with n the number of terms, not r.; mistake `rval/(1-rval)`, scores 0, hint: Hint: this uses only r in the numerator. The numerator must be a(1 − rⁿ), so both the first term a and the power n must appear.; mistake `ev(aval/(1-rval), simp)`, scores 0, hint: Hint: this is the sum to infinity, which is only valid when | r | < 1 and is for an infinite number of terms. Multiply by (1 − rⁿ) to get the sum of the first n terms.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: geometric progression; common ratio; nth term of a GP; partial sum of a GP; sum to infinity; algebraic fractions with powers, geometric progression, GP, partial sum, sum of first n terms, common ratio, geometric series, sum formula, arithmetic and geometric sequences, week 8
