GOAL: Compute an average speed from a distance and a time and give it with SI units to 4 significant figures.
DESCRIPTION: A template for STACK's units input. The student is told they run 100.0 m in 9.59 s and must give the average speed with its units, to 4 significant figures (about 10.43 m/s). One part, one units box `ans1`.
STRUCTURE: One part, one PRT `prt1` with one node.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: `prt1` compares `ans1` with `ta` (10.43 m/s) using a strict units test with option 4; strict means the units must be the teacher's, so the equivalent 0.01043 km/s is marked wrong. The input accepts 3 to 5 significant figures; an answer outside that range, or without units, is invalid rather than wrong.
FEEDBACK: Only right or wrong plus the units test's own messages; no worked solution. Penalty 0.1.
KEYWORDS: units, SI units, scientific units, average speed, speed distance time, metres per second, significant figures, physics, secondary school, STACK units input template

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
