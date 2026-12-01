GOAL (non-negotiable): Divide a cubic by a monic quadratic with long division, writing the quotient and remainder, then combining them into a single mixed-fraction form.
Kind of task: calculate
What the course has taught: polynomial long division; dividing polynomials with a remainder; writing a improper rational expression as a polynomial plus a proper fraction; expanding brackets to check a result
Source: Introductory-Mathematics/Week-02---Polynomials,-functions,-graphs-and-their-inverses/2-1-14-(Division-cubic-over-quadratic-all-steps).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Numbered parts:
(1) the polynomial quotient (the whole-number-style part of the division), entered as an expression in x.
(2) the remainder, the numerator left over after dividing, entered as a polynomial over Q (the proper fraction part's numerator).
(3) the full result written as the quotient plus the remainder over the divisor, entered in a single line of the form ? + (?)/(?).
RANDOMIZATION (negotiable): - coeffsP: makelist(rand_with_prohib(-7,7,[0]),k,4)
- Q: x^2+rand_with_prohib(-2,2,[0])*x+rand_with_prohib(-2,2,[0])
ANSWER TESTS (negotiable): Part 1: algebraic answer box; counts as right: any equivalent form; right answer ansBits[1]
Part 2: algebraic answer box; counts as right: any equivalent form; right answer ansBits[2]
Part 3: algebraic answer box; counts as right: any equivalent form; right answer ansBits[1]+ansBits[2]/Q
FEEDBACK (negotiable): Part 1: mistake `ansBits[2]`, scores 0.5, hint: Hint: you have given the remainder instead of the quotient. The quotient is the polynomial term you get first in the long division, not the leftover numerator.
Part 2: mistake `ansBits[2]`, scores 0.5, hint: Hint: check the remainder by multiplying the quotient by the divisor and subtracting from P. The leftover should have degree less than 2, so it is the remainder you need here.
Marking: penalty 0.1; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: polynomial long division; dividing polynomials with a remainder; writing a improper rational expression as a polynomial plus a proper fraction; expanding brackets to check a result, polynomial division, long division, cubic over quadratic, quotient and remainder, algebraic fraction, improper fraction, partial fraction setup, polynomial part
