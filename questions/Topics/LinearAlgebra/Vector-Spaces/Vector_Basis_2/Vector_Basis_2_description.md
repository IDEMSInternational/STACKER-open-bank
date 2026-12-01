GOAL (non-negotiable): (none)
Source: Topics/LinearAlgebra/Vector-Spaces/Vector_Basis_2.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part
RANDOMIZATION (negotiable): - am1: matrix([rand_with_step(-1,1,2),0,0,0,0],[0,rand_with_step(-1,1,2),0,0,0],[0,0,rand_with_step(-1,1,2),0,0],[0,0,0,rand_with_step(-1,1,2),0],[0,0,0,0,rand_with_step(-1,1,2)])
- A: for i:1 thru 4 do for j: i+1 thru 5 do am1[i,j]:ev(rand_with_step(-5,5,1))
- am3: matrix([rand_with_step(-1,1,2),0,0],[0,rand_with_step(-1,1,2),0],[0,0,rand_with_step(-1,1,2)])
- B: for i:1 thru 2 do for j: i+1 thru 3 do am3[i,j]:ev(rand_with_step(-5,5,1))
ANSWER TESTS (negotiable): matrix answer box; counts as right: any equivalent form; right answer copymatrix(am)
FEEDBACK (negotiable): mistake `2`, scores 0
Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)
