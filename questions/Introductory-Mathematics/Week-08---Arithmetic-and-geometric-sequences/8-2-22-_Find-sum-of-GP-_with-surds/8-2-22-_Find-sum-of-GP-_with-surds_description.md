GOAL (non-negotiable): Find the sum of the first several terms of a geometric progression whose terms contain surds, using the partial-sum formula with a common ratio that is itself a surd.
Kind of task: calculate
What the course has taught: geometric progression; common ratio; nth term of a GP; partial sum formula; surds and rationalising; equivalent algebraic forms
Source: Introductory-Mathematics/Week-08---Arithmetic-and-geometric-sequences/8-2-22-(Find-sum-of-GP-(with-surds)).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: the sum of the first n terms of the progression, as an algebraic expression
RANDOMIZATION (negotiable): - aval: ev(1+rand(3),simp)
- rval: one of sqrt(2), sqrt(3), sqrt(5)
- n: ev((rand(4)*2+5), simp)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer ev(sumtoinfinity*(1-rval^n), simp)
FEEDBACK (negotiable): mistake `ev(aval/rp1,simp)`, scores 0, hint: Hint: this looks like a sum with the ratio removed from the denominator. Check the formula a(1 − rⁿ)/(1 − r), which has (1 − r) in the denominator and rⁿ in the numerator.; mistake `ev(avalrval/rp1,simp)`, scores 0, hint: Hint: the numerator here is a·r over (1 + r), which is not the partial sum. The first term a must appear without being multiplied by r, and the denominator must be 1 − r.; mistake `sumtoinfinity*rval`, scores 0, hint: Hint: this is the sum to infinity multiplied by r, which drops the factor (1 − rⁿ). The partial sum needs the term rⁿ, so the answer must depend on n.; mistake `rval/(1-rval)`, scores 0, hint: Hint: this answer has no first term a and no power of n. Recall that the partial sum is a(1 − rⁿ)/(1 − r), so both a and rⁿ must appear.; mistake `ev(aval/(1-rval), simp)`, scores 0, hint: Hint: this is the sum to infinity, a/(1 − r), which applies only when | r | < 1. Here r is a surd greater than 1 in size, and the question asks for the first n terms, so multiply by (1 − rⁿ).
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: geometric progression; common ratio; nth term of a GP; partial sum formula; surds and rationalising; equivalent algebraic forms, geometric progression, GP sum, partial sum, surds, common ratio, sum of first n terms, geometric series, arithmetic and geometric sequences
