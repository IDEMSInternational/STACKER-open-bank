GOAL (non-negotiable): Tests whether a learner can find the single missing term in a left or right Riemann sum of g(x) = x^2 + 1 on [0,1], by evaluating the function at the grid point the sum leaves out.
Kind of task: calculate
What the course has taught: Riemann sums; left and right endpoint sums; evaluating a function at a grid point; partition of [0,1] into n equal subintervals; summation notation.
Source: Introductory-Mathematics/Week-10---Calculus-Concepts/10-3-3-(Understanding-Riemann-sums-(x^2+1-on-[0,1])).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Enter the value of the missing term g(i) for the omitted index i, as a number (e.g. the value of x^2+1 at that grid point).
RANDOMIZATION (negotiable): - n: one of 6, 7, 8
- ver: one of 1, 2
- missingterm: rand(makelist(i,i,imin+1,imax-1))
ANSWER TESTS (negotiable): numerical answer box; counts as right: exactly as written, up to order; right answer ev(f(i*Rend/n), i=missingterm)
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: Riemann sums; left and right endpoint sums; evaluating a function at a grid point; partition of [0,1] into n equal subintervals; summation notation., Riemann sum; left sum; right sum; area under curve; x^2+1; missing term; summation notation; partition; numerical integration; endpoint approximation
