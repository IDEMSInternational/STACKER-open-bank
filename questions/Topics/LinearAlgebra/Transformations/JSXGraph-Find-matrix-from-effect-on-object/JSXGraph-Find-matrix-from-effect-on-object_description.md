GOAL: The student practises finding the 2x2 matrix of a linear map from its effect on a shape, by reading off the images of the standard basis vectors.
DESCRIPTION: A JSXGraph diagram shows a green polygon P and its image Q under a linear map. The student enters the 2x2 matrix A of the map in a matrix input `ans1`.
STRUCTURE: One part, one PRT `prt1` with two nodes.
RANDOMIZATION: The matrix `Ta` is one of four: rows (0,-2),(1,0); (0,-1),(2,0); (0,2),(-1,0); (0,1),(-2,0), each a quarter turn combined with a stretch by 2 along one axis.
ANSWER TESTS: AlgEquiv against `Ta`.
FEEDBACK: The inverse matrix (mapping Q back to P) is recognised and earns 0.5 with a message that the direction is backwards. Any other numeric answer shows a new diagram of what the student's matrix does to P; non-numeric entries get a message instead. Penalty 0.1. The worked solution reads the second column from the image of (0,1), shown with arrows on a diagram, and the first column from the image of (2,2).
KEYWORDS: linear transformation, matrix of a linear map, image of a shape, standard basis vectors, columns of a matrix, rotation and stretch, JSXGraph, linear algebra, first-year university

<!-- written from the question by Claude Opus, 2026-12-02; edit it and the build keeps your text -->
