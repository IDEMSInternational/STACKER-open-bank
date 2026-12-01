GOAL (non-negotiable): Tests whether the learner can identify the single missing term in a left or right Riemann sum for x squared on [0,6] and evaluate the function at that sample point.
Kind of task: calculate
What the course has taught: Riemann sums; left and right endpoint approximations; sigma notation for finite sums; evaluating a function at a sample point; subinterval width as the interval length divided by n.
Source: Introductory-Mathematics/Week-10---Calculus-Concepts/10-3-2-(Understanding-Riemann-sums-(x^2-on-[0,6])).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Enter the value of the missing term, which is f evaluated at the omitted sample point i, that completes the bracketed sum.
RANDOMIZATION (negotiable): - n: one of 3, 6
- ver: one of 1, 2
- missingterm: rand(makelist(i,i,imin+1,imax-1))
ANSWER TESTS (negotiable): numerical answer box; counts as right: exactly as written, up to order; right answer ev(f(i*Rend/n), i=missingterm)
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: Riemann sums; left and right endpoint approximations; sigma notation for finite sums; evaluating a function at a sample point; subinterval width as the interval length divided by n., Riemann sum; left sum; right sum; sigma notation; x squared; definite integral approximation; endpoint rule; missing term; subinterval width; calculus concepts
