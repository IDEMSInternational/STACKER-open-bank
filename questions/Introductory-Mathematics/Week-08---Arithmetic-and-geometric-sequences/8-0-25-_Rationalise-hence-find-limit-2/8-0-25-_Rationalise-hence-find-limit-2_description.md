GOAL: Split a linear-over-linear fraction into a constant plus a proper fraction and use it to find the limit as n tends to infinity.
DESCRIPTION: The fraction (n+k)/(an+b) is shown with numbers. (a) In `ans2` the student writes it as a number plus a proper rational function; (b) in `ans3` the limit as n tends to infinity.
STRUCTURE: Two parts: (b) uses the split from (a); each has its own tree, `prt2` and `prt3`.
RANDOMIZATION: `a` from 2 to 6, `b` from -4 to 4 without 0, `k` from 0 to 4; the numerator is n+k.
ANSWER TESTS: (a) Any equivalent expression gets 0.5; the other 0.5 needs the answer minus the expected proper fraction `fracpart` to be a constant (the right form). Answer 1/a + (k-b/a)/(an+b). (b) The limit 1/a, any equivalent form.
FEEDBACK: An equivalent answer not in split form gets 0.5 and a note that the form is wrong; no other feedback. The worked solution does the split step by step and notes the fraction part tends to 0.
KEYWORDS: limit at infinity, rational function, proper fraction, polynomial division, limit of a sequence, linear over linear, sequences, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
