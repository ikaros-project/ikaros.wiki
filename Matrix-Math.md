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

