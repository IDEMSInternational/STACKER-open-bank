GOAL (non-negotiable): Integrate a rational function whose denominator is a squared linear term, by substituting R = x + n1 so the integrand splits into powers of R and reciprocal powers.
Kind of task: calculate
What the course has taught: indefinite integration; substitution (u = v + constant); expanding and dividing polynomials; integrating powers and 1/R^2 terms; logarithm integral; constant of integration
Source: Topics/Calculus/Integration/Int_Quotient_2.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: evaluate the indefinite integral of the quotient p(x)/(x+n1)^2 with respect to x, including the constant of integration
RANDOMIZATION (negotiable): - n1: integer 1..3
- n2: integer 1..2
- p: v^3 + sum((-1)^n2*(rand(5)+1)*v^k,k,1,2)+(-1)^n2*(rand(5)+1)
ANSWER TESTS (negotiable): algebraic answer box; counts as right: up to an added constant; right answer expand(int(f,v))+c
FEEDBACK (negotiable): mistake `p/q`, scores 0, hint: Hint: you have integrated the function back as it stands; the integral of a quotient is not the quotient itself, so rewrite it after substituting R = x + n1 and integrate term by term.; mistake `diff(f,v)`, scores 0, hint: Hint: differentiating the integrand gives its derivative, not an antiderivative; check your answer by differentiating it and confirming you recover the original function.
Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: indefinite integration; substitution (u = v + constant); expanding and dividing polynomials; integrating powers and 1/R^2 terms; logarithm integral; constant of integration, integration, indefinite integral, rational function, quotient, squared linear denominator, substitution, polynomial division, logarithm, partial fractions, constant of integration
