GOAL: Recognise which factorial identities are true and which are false.
DESCRIPTION: A multiple-select question: the student ticks, in the checkbox input `ans1`, every valid simplification among six offered identities such as (n+1)n! = (n+1)! or (n+1)!/n! = n+1, mixed with false ones such as n!+m! = (n+m)! or n!+n! = (2n)!.
STRUCTURE: One part, one tree `prt1`.
RANDOMIZATION: `multiselqnalpha` picks 3 of the 4 identities in `valid_simps` and 3 of the 4 in `invalid_simps` and builds the option list `mcq`; `version` records the choice; `corr1` is the list of correct options.
ANSWER TESTS: `ans1` against `corr1` (algebraic equivalence by default): the ticked list must be exactly the three valid identities; anything else scores 0.
FEEDBACK: No partial credit and no specific feedback. The general feedback lists the valid simplifications for the variant, without explaining why the others fail. Penalty 0.1.
KEYWORDS: factorial, factorial identities, simplifying factorials, true or false identities, multiple select, checkbox, preparation for the binomial theorem, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
