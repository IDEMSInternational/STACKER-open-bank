GOAL: Classify sequences as increasing, decreasing or neither by comparing consecutive terms.
DESCRIPTION: A table shows ten sequences by their first eight terms (squares, reciprocals, 1 - 1/2^n, -2n, a constant sequence, alternating sequences, a repeated-step sequence 6, 6, 7, 7, ... and irregular ones) in random order. For each the student picks Increasing, Decreasing, Neither or Both from a dropdown.
STRUCTURE: Ten independent parts, dropdowns `ans1` to `ans10`, each marked by its own PRT `prt1` to `prt10`.
RANDOMIZATION: The fixed list of ten sequences is shuffled with random_permutation; the order is recorded in the question note through `version`.
ANSWER TESTS: Each PRT compares the chosen string with its entry of `corr`: squares and 1 - 1/2^n are increasing, reciprocals and -2n decreasing, the other six neither. Each scores 1 or 0.
FEEDBACK: Right or wrong per row. The worked solution groups all ten sequences into increasing, decreasing and neither, and explains that equal consecutive terms or alternating values rule out both increasing and decreasing.
KEYWORDS: increasing sequence, decreasing sequence, monotonic sequence, classifying sequences, consecutive terms, constant sequence, alternating sequence, dropdown, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
