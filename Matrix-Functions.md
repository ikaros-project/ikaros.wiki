# Matrix Functions

## Initialization
```cpp
matrix A(2,3);			// matrix with 2 rows and 3 columns
matrix B(2, 3, 4, 5);		// matrix of four dimensions, rank = 4

matrix C = { 1, 2, 3 };		// one-dimensional matrix with size 3, a single row
matrix D = { {1, 2, 3 }, { 4, 5, 6} );	// two dimensional matrix with 2 rows and 3 columns
```

## Marginal cases

```cpp
matrix E;			// empty matrix, rank 0
matrix F = {}; 			// empty matrix, rank 0
matrix F(0); 			// empty matrix, rank 0
```

## Access

```cpp
float x = A(0);			// x = 2
float y = D(1,2);		// y = 6

D(0, 1) = 42;			// sets element of D
```


## Submatrix operations


```cpp
matrix J= D[1];			// J is a new matrix that shares data with D from row 1 = { 4, 5, 6 };

J(0) = 12;			// Also sets D(1, 0) to 12.
```

## Backward compatibility with C arrays

```cpp
D[1][2] = 55;			// Equivalent to next row
D(1, 2) = 55;			// Preferred way; more efficient
```

## Resize matrix

```cpp
D.resize(2, 2);			// Must be contained within original size
D.resize(2, 3);			// Restore original size
//D.resize(10, 20);		// throws exception, reallocation not allowed
// D.resize(1);			// throws exception, rank cannot be changed
D.resize(0, 0);			// empty matrix is allowed
```

## Get size of matrix

```cpp
D.rank();			// number of dimenions of the underlying array
D.size();			// number of elements in the matrix
D.size(0);			// size of the first dimension
D.size(1);			// size of the second dimension
D.size_x();			// size of the last dimension
D.size_y();			// size of the second to last dimenions
D.size_z();			// etc
D.rows();				// same as size_x()
D.cols();			// same as size_y()
```

For two dimensional matrix size(0) = size_y() and size(1) = size_x.

##  Tables

```cpp
matrix T(10, 2);		// 10 rows, 2 columns = maximum storage
T.set_name("T");		// Name the matrix "T"
T.set_labels(1, "X", "Y");	// Name the columns (dim 1) "X" and "Y".
T.resize(0, 2);			// no rows, space for 2 columns

T.push( {5, 6} );		// push a row to the end of the table

matrix R = { 7, 8 };
T.push(R);


matrix G = T.pop();		// G = { 7, 8 }; A copy of the last row in T that is removed from T.

matrix H(2);
H.pop(T);			//The last row of T is copied to H. No memory allocation.
```

##  Making a table on one line

```cpp
matrix T2 = matrix(10, 2).resize(0, 2).set_name("T2");
```

## Accessing a row of a table

```cpp
matrix row = T[3];		// row "points" to row 3 of the matrix; will throw exception if there
				// is less than four rows

int row_count = T.rows();	// the number of rows in T
row_count = T.size(0);		// equivalent
row_count = T.size_y();	// equivalent for two-dimensional matrix ***** check code *****
				// x, y, z counts from the back
```

## Assignment

```cpp
matrix  I = A;			// I is a copy of A that shares data with A

I(1) = 9;			// Also sets A(1) to 9
```

## Assign value (copy into)

```cpp
A.assign( { 8, 9} );		// set A to { 8, 9 }. Data is copied.
A.assign(R);			// copy { 7, 8 } from R to A
A.assign(5);			// set all elements of A to 5, i. e. A = { 5, 5 }

A,reset();			// set all elements of A to 0
```

## Scalar operations

```cpp
A.add(2);			// Add a scalar to every element of A
A.subtract(3);
A.multiply(7);
A.divide(4);
```

## Functions can be linked on one line

```cpp
A.add(2).multiply(7);

## element-wise matrix operations

matrix K = { 10, 20 };

A.add(K);			// Add elements of K to elements of A
A.subtract(K);			// etc
A.multiply(K);
A.divide(K);
```

## Apply lambda expressions

```cpp
A.apply([](float x) {return x+2; });			// Add 2 to all elements of A
A.apply(B, [](float x, float y) {return x+y; });		// Add elements of A and B and assign to A
A.apply(B, C, [](float x, float y) {return x+y; });	// Add elements of B and C and assign to A
```


## Matrix multiplication

```cpp
matrix L(2, 1);

L.matmult(C, D);		// C*D is assigned to L which must have correct size.
				//trows exception if matrix sizes are not correct
```

