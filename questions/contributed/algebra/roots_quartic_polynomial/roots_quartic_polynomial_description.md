GOAL: The student finds all real roots of a monic quartic polynomial given in expanded form. They spot one integer root, divide it out, and solve the remaining cubic or quadratic. In some variants an irreducible quadratic factor gives no real roots, and the student must leave it out. Task type: calculate.

DESCRIPTION: The student sees one polynomial p(x) in expanded form. They enter the set of all its real roots in one algebraic input, in curly brackets, for example {-3, 1, 2, 5}. A repeated root is listed once. No root is given as a hint. The input refuses anything that is not a set of integers (a letter, a bare number, an expression), so a typo costs no attempt.

STRUCTURE: A single part with one input (ans1) and one grading tree (prt_ans1).

RANDOMIZATION:
- typ (0 or 1) picks the variant type, so both types are about equally frequent.
- typ=0: four distinct non-zero integer roots from -6..6.
  - sub=1: a ± pair (a0, -a0) gives a difference-of-squares factor. The other two roots are drawn from the pool excluding ±a0.
  - sub=0: four roots drawn freely from the pool.
- typ=1: two distinct non-zero integer roots from -6..6, times an irreducible quadratic x^2+p0*x+q0. p0 is in -4..4, and q0 is in 1..9 but raised to at least floor(p0^2/4)+1 so the discriminant is always negative.
- The polynomial is always monic and shown expanded.

ANSWER TESTS: The answer must equal the set of real roots (AlgEquiv against ta1), in any order. The right roots are required, so form alone earns nothing. The input forbids floats and uses a validator that accepts only a set of integers. The validator also lets through sets containing %i, so a complex entry is marked rather than refused.

FEEDBACK:
- Exact set: 1.
- Non-empty proper subset of the real roots: 0.5, with "some roots are missing; dividing out a found root leaves a smaller polynomial".
- All signs flipped (negta): 0, with "the factor (x-a) gives the root x=a".
- typ=1 only: a set containing %i scores 0, with "a negative discriminant means no real roots".
- Anything else: 0, with generic advice (try small divisors of the constant term, divide, substitute back).
- The worked solution applies the factor theorem to find one root and divides it out. It then solves the remaining cubic or quadratic and checks the discriminant of any quadratic.
- Penalty 0.1.
- Silent marks: none intended. Every route to 0 shows a message.

IMPLEMENTATION NOTES:
- In a plain algebraic input, a letter in the set was marked wrong instead of refused. The custom validator validate_realset fixes this.
- The validator refuses a non-set or a non-integer entry, but allows %i. The set-size message from the answer test ("should have n elements") can still appear alongside the PRT feedback.
- negta equals ta1 when the real roots are symmetric about 0 (the sub=1 type with ±b extra roots, or typ=1 with roots ±k). The correct answer then scores 1 rather than reaching the sign-flip node. The flipped-sign qtest therefore has no fixed expectation on every draw.
- The complex-roots node (node 3) is reachable only when typ=1. Its qtest was dropped because the outcome varies with the variant. This branch is not covered by a test.
- The question's own penalty was set to 0.1. The questionnote also records it.

KEYWORDS: polynomial roots, quartic, factor theorem, polynomial division, irreducible quadratic, discriminant, real roots, set answer, algebra, pre-calculus, first-year university or upper secondary

QUALITY: 4
