GOAL (non-negotiable): Recognise which graphed functions are one-to-one, so that each output comes from exactly one input and an inverse exists.
Kind of task: classify
What the course has taught: one-to-one functions; invertibility; horizontal line test; range and domain; odd and even power functions; exponential, arctangent, trigonometric and reciprocal-square functions
Source: Features/input-type-sample-questions/Checkbox_plots_in_options.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: Tick every graph, out of the four or so shown as options, whose function is invertible.
RANDOMIZATION (negotiable): - sel_cor: maplist(lambda([ex], [ex, true]), rand_selection(corbase, 2))
- sel_incorr: maplist(lambda([ex], [ex, false]), rand_selection(wrongbase, 2))
- opts: random_permutation(append(sel_cor,sel_incorr))
ANSWER TESTS (negotiable): checkbox answer box; counts as right: the right option
FEEDBACK (negotiable): Marking: penalty 0.1
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: one-to-one functions; invertibility; horizontal line test; range and domain; odd and even power functions; exponential, arctangent, trigonometric and reciprocal-square functions, invertible function; one-to-one; horizontal line test; inverse function; graph; multiple choice; checkbox; plots in options
