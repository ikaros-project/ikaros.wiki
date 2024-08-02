This page describes some of the basic mathematical functions that are included in the ikaros matrix class. For basic matrix operations see [Matrices](https://github.com/ikaros-project/ikaros/wiki/matrices)

# Element-wise functions with scalar. 

Each element of a matrix is modified with the constant c.

```C++
matrix & add(float c);
matrix & subtract(float c);
matrix & scale(float c);
matrix & divide(float c);
```

For example, to add 5 to each element of a matrix:

```C++
matrix m = {{1, 2}, {3, 4}};
m.add(5);
```

# Element-wise functions with two matrices.

The folloing functions modifies the value of each element wit a value from another matrix. Both matrices must have the same dimensions.

```C++
matrix & add(matrix A);
matrix & subtract(matrix A);
matrix & multiply(matrix A);
matrix & divide(matrix A);
```

For example, here the matrix B is added to matrix A:

```C++
matrix A = {{1, 2}, {3, 4}};
matrix B = {{0, -1}, {7, 2}};
A.add(B);
```

Similarly, two matrices can be combined into a third matrix:

```C++
matrix A = {{1, 2}, {3, 4}};
matrix B = {{0, -1}, {7, 2}};
matrix C;
C.add(A, B);
```


In this case, C must be either empty or have the same dimensionality as A and B.

# Matrix multiplication

Two matrices can be multiplied with the matmul function:

```C++
matrix A = {{1, 2}, {3, 4}};
matrix B = {{0, -1}, {7, 2}};
matrix C;
C.matmul(A, B);
```

Here, C must be either empty or have the correct size for the resulting multiplication.


