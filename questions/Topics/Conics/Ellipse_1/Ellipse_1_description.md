GOAL (non-negotiable): Given the two foci and the semi-major axis of an ellipse, find the centre and the two semi-axes that give its standard shifted equation.
Kind of task: calculate
What the course has taught: ellipse standard form; centre as midpoint of foci; focal distance c; eccentricity; relation a squared equals b squared plus c squared; shifted (translated) conics
Source: Topics/Conics/Ellipse_1.xml (CC BY-SA 4.0)
STRUCTURE (non-negotiable): Single part: list [x_c, y_c, a, b] giving the centre and the two semi-axes of the ellipse
RANDOMIZATION (negotiable): - xc: integer 1..7
- yc: -(rand(7)+1)
- a: integer 2..7
ANSWER TESTS (negotiable): algebraic answer box; counts as right: any equivalent form; right answer [xc,yc,a,b]
FEEDBACK (negotiable): mistake `correctanswer[1]`, scores 0, hint: Check the x-coordinate of the centre: it is the midpoint of the two foci, so recompute the average of their x-values.; mistake `correctanswer[2]`, scores 0, hint: Check the y-coordinate of the centre: it is the midpoint of the two foci, so recompute the average of their y-values.; mistake `correctanswer[3]`, scores 0, hint: Check the value of a: it is the semi-axis along the direction of the major axis, and it must be the smaller of the two semi-axes if the foci lie on the horizontal line.; mistake `correctanswer[4]`, scores 0, hint: Check the value of b: it is the semi-axis perpendicular to the foci line, found from b squared equals a squared minus c squared (or the reverse, depending on which axis holds the foci).
Marking: penalty 0
Solution and hints: worked solution shown after the attempt
PRT/QTEST SUGGESTIONS: (none)
REFERENCE POINTERS (optional): (none)
ADDITIONAL LANGUAGES (optional): (none)

KEYWORDS: ellipse standard form; centre as midpoint of foci; focal distance c; eccentricity; relation a squared equals b squared plus c squared; shifted (translated) conics, ellipse, foci, semi-major axis, centre, midpoint, eccentricity, standard form, shifted ellipse, semi-minor axis, conic
