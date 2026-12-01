GOAL (non-negotiable): Differentiate a cosine of a scaled variable with respect to that variable, applying the chain rule to get the inner-coefficient factor.
Kind of task: calculate
What the course has taught: derivative of cosine; chain rule; differentiation with respect to a chosen variable; the sine derivative sign
Source: Calculus-Refresher/CR_Diff_01/CR-Diff-01-basic-2-i.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: differentiate the cosine of a random multiple of the variable, with respect to that variable, as a algebraic expression
RANDOMIZATION (negotiable): - v: one of x, z, t
- rdm: (rand(6)+3)*pi
- Cases: cos(mx) with m a random multiple of pi, for x, z or t
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer diff(p,v)
FEEDBACK (negotiable): mistake `diff(p,v)/rdm`, scores 0, hint: Hint: you divided by the inner coefficient instead of multiplying; the chain rule brings that factor in as a multiplier.; mistake `-diff(p,v)`, scores 0, hint: Hint: you gave the negative of the correct answer; check the sign of the cosine's derivative.; mistake `-rdm*sin(v)`, scores 0, hint: Hint: you dropped the coefficient inside the sine; the sine's argument must also carry the scaling constant.
Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: derivative of cosine; chain rule; differentiation with respect to a chosen variable; the sine derivative sign, differentiate, derivative, cosine, chain rule, basic functions, calculus refresher, sine, scalar factor
