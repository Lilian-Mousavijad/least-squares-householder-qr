# Least-Squares Method Using Householder QR Decomposition

## Overview

This project implements the least-squares method in Python using Householder QR decomposition.

The implementation solves systems of linear equations, including overdetermined systems, by constructing the normal equations and applying Householder transformations to obtain an upper-triangular system.

The solution is calculated using back substitution. The implementation also calculates the Euclidean norm of the residual to measure the difference between the calculated solution and the original system.

The project is implemented from scratch using core Python, without relying on external numerical libraries.

## Mathematical Background

Consider a system of linear equations:

$$
Ax=b
$$

where:

- (A) is the coefficient matrix.
- (x) is the unknown solution vector.
- (b) is the right-hand-side vector.

For an overdetermined system, an exact solution may not exist. The least-squares method aims to find an approximate solution that minimizes the sum of the squared residuals:

$$
\min_x |Ax-b|\_2^2
$$

The solution is obtained using the normal equations:

$$
A^T Ax=A^T b
$$

The implementation then applies QR decomposition to the matrix (A^T A):

$$
A^T A=QR
$$

where (Q) is an orthogonal matrix and (R) is an upper-triangular matrix.

Multiplying the normal equations by (Q^T) gives:

$$
Q^T QR x=Q^T A^T b
$$

Since (Q^T Q=I), the system becomes:

$$
Rx=Q^T A^T b
$$

The resulting upper-triangular system is solved using back substitution.

## Householder Transformations

Householder transformations are used to construct the QR decomposition by eliminating entries below the diagonal of a matrix.

For a vector (u), a Householder matrix is defined as:

$$
H=I-\frac{2uu^T}{u^Tu}
$$

Applying successive Householder transformations produces an upper-triangular matrix (R). The accumulated transformations form the orthogonal matrix (Q).

This implementation constructs and applies these transformations explicitly using matrix operations.

## Implementation

The implementation is written using core Python and includes the following functions:

- `matrix_multiply(matrix_a, matrix_b)`: Multiplies two matrices.
- `transpose(matrix)`: Calculates the transpose of a matrix.
- `scalar_multiply(number, matrix)`: Multiplies a matrix by a scalar.
- `add_matrices(matrix_a, matrix_b)`: Adds two matrices.
- `identity_matrix(n)`: Constructs an identity matrix.
- `embed_householder(h, n)`: Embeds a smaller Householder matrix into a larger identity matrix.
- `householder_qr(matrix)`: Performs QR decomposition using Householder transformations.
- `back_substitution(matrix, b)`: Solves an upper-triangular system.
- `least_squares(a, b)`: Calculates the least-squares solution and the residual norm.
- `test_min_square()`: Tests the implementation using two systems.
- `main()`: Runs the method on the original example.

The implementation also includes input validation, avoids modifying the original input data, and handles zero Householder vectors and singular or nearly singular triangular systems.

## Residual Norm

After calculating the solution, the implementation evaluates the residual vector:

$$
r = Ax - b
$$

It then calculates its Euclidean norm:

$$
\|r\|_2 = \sqrt{\sum_{i=1}^{m} (Ax-b)_i^2}
$$

The residual norm provides a measure of how closely the calculated solution satisfies the original system. A smaller value indicates a smaller residual.

## Example

The original example uses the following system:

$$
A=
\begin{bmatrix}
0&2&0&1\\
2&2&3&2\\
4&-3&0&1\\
6&1&-6&-5
\end{bmatrix}
$$

$$
b=
\begin{bmatrix}
0\\-2\\-7\6
\end{bmatrix}
$$

The calculated solution is:

$$
x=
\begin{bmatrix}
-0.5\\
1\\
1/3\\
-2
\end{bmatrix}
$$

Since this is a square system with an exact solution, its residual norm is approximately zero.

The test function also includes an overdetermined system to demonstrate the least-squares approximation.

## Numerical Considerations

This implementation uses the normal equations, (A^T A x=A^T b), before applying Householder QR decomposition.

Although this approach provides a way to solve least-squares problems using QR decomposition, forming (A^T A) can increase the condition number of the problem and amplify numerical errors, particularly for ill-conditioned matrices.

## What I Learned

Through this project, I gained practical experience with:

- Implementing the least-squares method using Python.
- Understanding and constructing the normal equations.
- Implementing QR decomposition using Householder transformations.
- Applying matrix operations to construct orthogonal and upper-triangular matrices.
- Solving upper-triangular systems using back substitution.
- Calculating and interpreting the residual norm.
- Understanding the numerical limitations of forming normal equations.
- Translating mathematical methods into reusable Python functions.

## Requirements

- Python 3
- No external libraries required.

## How to Run

1. Download the repository by clicking **Code → Download ZIP**.
2. Extract the downloaded ZIP file.
3. Open a terminal in the extracted project directory.
4. Run the program:

```bash
python least_squares_qr.py
```

The program will run the original example and display the calculated solution, residual norm, and the (Q) and (R) matrices.

## Testing

The implementation includes two test cases:

1. The original square system, which has an exact solution.
2. An overdetermined system, which demonstrates the least-squares approximation.

To run the tests, open a terminal in the project directory and execute:

```bash
python -c "from least_squares_qr import test_min_square; test_min_square()"
```

The tests display the input systems, expected and calculated solutions, expected and calculated residual norms, and the status of each test.
