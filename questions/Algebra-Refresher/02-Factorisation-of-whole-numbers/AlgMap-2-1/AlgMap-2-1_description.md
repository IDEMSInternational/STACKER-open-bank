GOAL: The student practises writing a whole number as a product of prime powers.
DESCRIPTION: The student sees a whole number built from the primes 2, 3, 5 and 7 and enters its prime factorisation written as powers of primes in one algebraic box. One part.
STRUCTURE: A single part with one input `ans` and one tree `prt1`.
RANDOMIZATION: `n` is 2 to the power 2 or 3, times 3 to the power 1 or 2, times 5 to the power 0 or 1, times 7 to the power 0 or 1, giving 16 possible numbers from 12 to 2520.
ANSWER TESTS: The answer `ta` is factor of `n`, for example 2^3*3^2*5. Node 0 uses EqualComAss with simplification off, so the prime powers must match in any order.
FEEDBACK: An answer equal in value to `n` but not in that form (the number itself, or repeated factors like 2*2*2) gets 0 and a message that it is not fully factored. Other wrong answers get 0 silently. The worked solution describes repeated division by the smallest primes and shows the factorisation. Penalty 0.1.
KEYWORDS: prime factorisation, prime factors, powers of primes, factor trees, whole numbers, number theory, algebra refresher, secondary school, university bridging

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
