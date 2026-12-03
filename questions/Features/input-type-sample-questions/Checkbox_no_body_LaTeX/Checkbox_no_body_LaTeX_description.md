GOAL: A test fixture for the checkbox input: it checks that LaTeX appearing only in the options (and nowhere in the question body) is displayed properly.
DESCRIPTION: A demonstration of the checkbox input. The body holds only a sentence saying it has no LaTeX, then one checkbox list. The options are 2cos(2x), sin(2x), its antiderivative -cos(2x)/2, cos(2x)+c, and a text option "Something random". The student ticks options; there is one box.
STRUCTURE: One part, one checkbox input `ans1`, one PRT `prt1` with a single node.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1` compares the ticked list with [diff(p,x), null] by algebraic equivalence: full marks only for ticking the derivative 2cos(2x) together with the "Something random" option (whose value is null and which `tao` marks as correct). Anything else scores 0.
FEEDBACK: No feedback text and no worked solution; a wrong selection simply scores 0, with penalty 0.1.
KEYWORDS: checkbox input, multiple response, LaTeX in options, derivative of sin(2x), chain rule, STACK input type demo, STACK test question

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
