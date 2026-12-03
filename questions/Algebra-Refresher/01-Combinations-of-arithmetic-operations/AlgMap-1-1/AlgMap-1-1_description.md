GOAL: The student practises adding a negative integer by rewriting it as a subtraction.
DESCRIPTION: The student sees a sum of a positive integer and a bracketed negative integer, a + (-b), and types its value as a single integer in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` marked by one tree `prt1`.
RANDOMIZATION: `a` and `b` are each drawn from the integers 1 to 16, independently, so the result `p` = a - b can be positive, zero or negative.
ANSWER TESTS: The answer `ta` is the integer a - b. Node 0 uses EqualComAss with simplification off, so only the integer itself (up to order) earns full marks.
FEEDBACK: An answer that is algebraically equal but still contains an operation, such as a-b typed literally, gets 0 and a message that a single integer is wanted. Any other wrong answer gets 0 with no message. The worked solution restates adding a negative as subtracting and shows the value. Penalty 0.1.
KEYWORDS: integer arithmetic, adding a negative number, subtraction, sign rules, directed numbers, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
