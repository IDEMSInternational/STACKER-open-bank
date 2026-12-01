GOAL (non-negotiable): Converting a complex number given as modulus and argument (polar form) into Cartesian form p + qi, using cosine and sine of an angle that is a rational multiple of pi.
Kind of task: calculate
What the course has taught: polar form of complex numbers; modulus and argument; cosine and sine of standard angles; Cartesian form p + qi; real and imaginary parts
Source: Topics/Complex-Numbers/Complex_Convert_2.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Write the complex number with modulus r and argument θ in the form p + qi, with exact values.
RANDOMIZATION (negotiable): - fr: one of 1/6, 1/3, 1/4, 1/2, 3/4, 2/3
- argz: ((-1)^rand(2))*Pi*fr
- absz: integer 2..6
ANSWER TESTS (negotiable): algebraic answer box; counts as right: exactly as written, up to order; right answer ev(pval + qval * i, simp)
FEEDBACK (negotiable): mistake `ev(realpart(z1),simp)`, scores 0.33, hint: Hint: the real part is r·cos(θ). Check that you used the cosine of the argument, and that the sign matches the quadrant the argument points into.; mistake `ev(imagpart(z1),simp)`, scores 0.33, hint: Hint: the imaginary part is r·sin(θ). Check that you used the sine of the argument, and that the sign matches the quadrant the argument points into.
Marking: penalty 0; partial credit for named mistakes
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: polar form of complex numbers; modulus and argument; cosine and sine of standard angles; Cartesian form p + qi; real and imaginary parts, complex number, modulus, argument, polar form, Cartesian form, convert, p + qi, trigonometry, standard angles, real part, imaginary part
