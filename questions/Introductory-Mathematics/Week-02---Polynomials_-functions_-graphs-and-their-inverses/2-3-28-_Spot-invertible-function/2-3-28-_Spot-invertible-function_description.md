GOAL (non-negotiable): Recognise which graphs show a function that takes each output value only once, so that it has an inverse.
Kind of task: classify
What the course has taught: one-to-one functions; horizontal line test; invertibility of a function; odd powers; even powers; inverse trigonometric and exponential functions; graphs of polynomials and rational functions
Source: Introductory-Mathematics/Week-02---Polynomials,-functions,-graphs-and-their-inverses/2-3-28-(Spot-invertible-function).xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Tick every graph shown that belongs to an invertible function, from a random selection of four graphs (two invertible, two not).
RANDOMIZATION (negotiable): - sel_cor: maplist(lambda([ex], [ex, true]), rand_selection(corbase, 2))
- sel_incorr: maplist(lambda([ex], [ex, false]), rand_selection(wrongbase, 2))
- opts: random_permutation(append(sel_cor,sel_incorr))
ANSWER TESTS (negotiable): checkbox answer box; counts as right: the right option
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: one-to-one functions; horizontal line test; invertibility of a function; odd powers; even powers; inverse trigonometric and exponential functions; graphs of polynomials and rational functions, invertible function; one-to-one; horizontal line test; inverse function; graph; checkbox; spot invertible; monotonic; injective
