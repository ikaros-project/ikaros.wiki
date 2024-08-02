The matrix is the most fundamental data type in Ikaros. It is used for all communication between modules and for computation within every module. A matrix in Ikaros is a multidimensional array of floats.


A matrix is characterised by its rank and its size. The rank describes the dimensionality of the matrix. A normal two-dimensional matrix has rank 2. This can also be called a table. A row of floats has rank 1. And a single scalar value has rank 0. This allows for a matrix algebra over matrices that includes operations that changes the dimensionality of a matrix.

The size of a matrix is the number of values in each dimensions. For example, a 2x3 matrix has two rows of three elements each. Its rank is 2.

## Creating a matrix

The simplest way to declare a matrix is as:

```C++
matrix m;
```

This will create an empty matrix of rank 0.

A matrix can also be created with a particular size, for example:

```C++
matrix m(4,2,3);
```

This would create a matrix of rank three with the sizes 4, 2 and 3 for the three dimensions.

Matrices can be initialized from an initialization list.
A two dimensional matrix in Ikaros can be defined inline as

```C++
matrix m = {{1, 2, 3}, {4, 5, 6}};
```

This would create a 2x3 matrix and assign it to the variable m. This type of initialization also works for higher dimensions.

A matrix can be assiged from a string. This only works for one or two-dimensional matrices. A comma is used to separate individual values on a row and a semicolon is used to end a row.

```C++
matrix m = "1, 2; 3 4"; // 2x2 matrix

matrix n = "1, 2";  // Row vector

matrix o = "1; 2";  // Column vector
````

## Accessing the elements of a matrix

Elements of a matrix are accessed using parenthesis notation. For a two-dimensional matrix the first index is the row and the second is the column.

```C++
m(1,2) = 42;
x = m(1,2);
```

Submatrices are accessed using square brackets. For a two dimensional matrix the following would access the second row:

```C++
m[1];
```

The same notation works for higher dimensional matrices. This means that elements can also be accessed using square brackets, but this is less efficient:

```C++
m[1][2] = 42;
x = m[1][2];
```

Note that it is possible to access a part of a matrix with the bracked notaion but not using the parantheses notaition. For example, if m is a three dimensional natrix:

```C++
matrix m = {{{1, 2}, {3, 4}}, {{5, 6}, {7, 8}}};

matrix x = m[1];    // This is ok, x = {{5, 6}, {7, 8}}
matrix y = m(1);    // This is an error and will throw and exception
```

By default matrix data is shared but can be copied using the copy() function.

```C++
matrix m = {1, 2};
matrix n = m;

matrix o;
o.copy(m);

n(1) = 5; // Both m and n will now be {1, 5} but o is still {1, 2}
```

## Printing a matrix

We can print the matrix using

```C++
std::cout << m << std::endl;
```
Alternatively, the print function can be used:

```C++
m.print();
```

The print function also allows for a variable name to be added:

```C++
m.print("m");
```

## Getting information about a matrix

The internal data structures of a matrix can be printed using info()

```C++
m.info();
```

The rank of a matrix is obtained using the rank function. This is the dimensionality of the matrix (and not the matrix rank (that can be obtained using the matrank-function instead, once implemented...):

```C++
m.rank();
```

The size of each dimension of a matrix is obtained using the shape function:

```C++
std::vector<int> s =  m.shape();
```

The total number of elements in a matrix is given by the size function:

```C++
int s =  m.size();
```

The size of an individual dimension is accessed using the size function with an index:

```C++
int s =  m.size(1);
```

There are number of convenience functions to access eth sizes of two dimensional matrices:

```C++
    m.rows();
    m.cols();
    m.size_x();
    m.size_y();
```


## Naming matrix and dimensions

A matrix can be given a name that is used when it is printed:

```C++
m.set_name ("m")
m.print();
```

Individual elements of a dimensions can also be named:

```C++
m.set_labels(0, "Row1", "Row2");
m.set_labels(1, "Col1", "Col2, Col3");
m.print();
```

To inspect the internal structure of a matrix use the function info() to print all internal values:

```C++
m.info();
```

The JSON representation of a string can be obtained by the json() function:

```C++
std::string s = m.json();
```

# Ranges

Ranges are used to iterate over indices in one or several dimensions. 

```C++
range(n) // range of a single value n
```
```C++
range(n,m) // range from n to m-1
```
```C++
range(n,m,i) // range from n to m-1 with step i
```
```C++
range(n,m,-i) // range from n to m-1 with step i in reverse order
```
Range over several dimensions
```C++
range r;
r.push(0, 5); // first dimension goes from 0 to 4
r.push(2, 4); // second dimension goes from 2 to 3
```
Loop over a range in one or several dimensions:
```C++
for(; r.more(); r++)
   std::cout << r << std::endl;
```
Print a range in bracket style by converting to a string:
```C++
std::cout << std::string(r) << std::endl; // will print [0:5][2:4]
```
Set a range from a string:
```C++
range r("[0:5][2:4:-1]");
```
This looks like ranges in Python but the semantics is different. The first value should always be the lower number even for a negative increment. A negative increment will generate exactly the same numbers as a positive but in reverse order.

Examples:

```C++
range r(0,16,7); // generates 0, 7, 14
range r(0,16,-7); // generates 14, 7, 0
```

Print numbers 0 to 4.

```C++
for(range r=range(0,5);r.more();r++)
   std::cout << r << std::endl;
```
