GOAL: Calculate the molar mass of a compound from its formula by summing atomic masses weighted by atom counts, with units.
DESCRIPTION: A chemistry demonstration of STACK's units input and its chemical data: the student is shown a formula (water, carbon dioxide or calcium carbonate), typeset with mhchem, and enters its molar mass with units in one units box `ans1`.
STRUCTURE: One part, one input, one PRT `prt1`.
RANDOMIZATION: `CL` is one of three compounds (H2O, CO2, CaCO3); the formula string `CN`, the key `ta1` and the table of atomic masses `tt` follow from it.
ANSWER TESTS: STACK's Units test against `ta1` with option 3 (three significant figures): 1 or 0. `ta1` is the sum of atom counts times atomic masses from STACK's chemistry data, rounded to 3 significant figures, in g/mol. The input requires between 3 and 6 significant figures and accepts negative powers in units.
FEEDBACK: No node messages beyond the test's own. The worked solution gives the general formula, a table of the atomic masses used, and the sum written out term by term with a castext loop.
KEYWORDS: molar mass, relative atomic mass, chemical formula, units, significant figures, g/mol, chemistry, STACK units input

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
