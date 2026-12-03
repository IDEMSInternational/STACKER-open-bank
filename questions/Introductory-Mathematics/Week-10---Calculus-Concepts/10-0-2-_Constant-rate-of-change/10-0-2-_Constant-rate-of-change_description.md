GOAL: Read a constant rate of change from a distance-time table as the gradient of a line and interpret it as speed.
DESCRIPTION: A table gives distance every 30 seconds over two minutes, from 0 to 360 metres in equal steps of 90. Two algebraic boxes: `ans1` for the gradient m of the line, `ans2` for the speed in metres per second. One part with two boxes.
STRUCTURE: Both inputs are marked by one PRT `prt1`: node 0 checks `ans1` (0.5), then node 1 checks `ans2` (adds 0.5) whatever node 0 found.
RANDOMIZATION: None: the values are fixed.
ANSWER TESTS: Both boxes are compared with `ta` = 30 by algebraic equivalence.
FEEDBACK: No particular mistake is recognised; penalty 0.1. The worked solution computes m as (180-90)/30 and says the speed equals the gradient.
KEYWORDS: gradient, rate of change, constant rate of change, speed, distance-time graph, reading a table, straight line, calculus concepts, introductory university mathematics

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
