GOAL: Show the string input in two roles: one sent to the CAS and marked, one only stored, as might be used for applet state.
DESCRIPTION: A demonstration of the string input. The page has two text boxes: the first is checked against the phrase "Hello world"; the second is hidden from the answer display and not marked, with a note that such an input could hold JSXGraph or GeoGebra state. Two boxes.
STRUCTURE: Two string inputs `ans1` and `ans2`; one PRT `prt1` that reads only `ans1`.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `ans1` is compared with "Hello world" by StringSloppy (case and spacing are relaxed); a match scores 1. `ans2` is not marked.
FEEDBACK: No feedback text or worked solution; penalty 0.1 on a wrong try.
KEYWORDS: string input, text answer, StringSloppy, hidden input, applet state storage, JSXGraph, GeoGebra, STACK input type demo

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
