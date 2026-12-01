GOAL (non-negotiable): Evaluate a sum of two definite integrals of the same polynomial over adjacent intervals, using the antiderivative and the rule that reversing limits flips the sign.
Kind of task: calculate
What the course has taught: definite integral as F(b) - F(a); integrating polynomials term by term; additivity of definite integrals over adjacent intervals; sign change when limits are swapped; no constant of integration in definite integrals
Source: Calculus-Refresher/CR_Int_12/CR-Int-12-definite-2.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: evaluate the sum of the integral of the polynomial from a lower limit to a middle limit and from the middle limit to an upper limit, as a single number
RANDOMIZATION (negotiable): - rdm2: integer 3..5
- rdm3: -rand(5)-1
- rdm4: integer 2..3
- rdm5: integer 0..1
- rdm6: integer 4..5
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer int(p,v,rdm5,rdm6)
FEEDBACK (negotiable): mistake `-int(p,v,rdm5,rdm6)`, scores 0, hint: Hint: the answer is the negative of the correct value. Check the order of the limits: the upper limit goes on top, and swapping them changes the sign.; mistake `int(p,v,rdm5,rdm6)+c`, scores 0, hint: Hint: definite integrals have a fixed numerical value, so no constant of integration is added. Remove the "+c".
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: definite integral as F(b) - F(a); integrating polynomials term by term; additivity of definite integrals over adjacent intervals; sign change when limits are swapped; no constant of integration in definite integrals, definite integral; evaluate; polynomial; sum of two integrals; limits of integration; fundamental theorem of calculus; antiderivative; adjacent intervals; additivity
