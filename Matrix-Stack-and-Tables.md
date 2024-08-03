# Tables

Matrices can be put into a stack using the function push() and removed with the function pop().

To define a table there rows are added one by one, first declare a matrix that will fit all the rows, then use push to add each row.

```C++
    matrix T(10,3); // The table T can contain maximally 10 rows with 3 columns each.
    T.resize(0,3);  // Clear the table by setting the number of rows to 0.

   // Define a number or arrays am b, and c:

    matrix a = {1, 2, 3};
    matrix b = {2, 3, 4};
    matrix c = {7, 6, 5};

   // Push the first two rows
    T.push(a);
    T.push(b);

    T.print("T"); // Will print a 2x3 matrix

    T.push(c);

    T.print("T"); // Will print a 3x3 matrix

    matrix row(3); // Define an empty row

    row.pop(T); // Pop the last row from the table to the matrix row

    row.print("row"); 
    T.print("T"); // The table is now a 2x3 matrix again

```

# Naming dimensions

Individual elements of a dimensions can be named:

```C++
m.set_labels(0, "Row1", "Row2");
m.set_labels(1, "Col1", "Col2, Col3");
m.print();
```

For a matrix used as a table it is useful to name the different columns:

```C++
matrix table(10,3); // The table can contain maximally 10 rows with 3 columns each.
table.set_name ("My Table");
table.set_labels(1, "A", "B, C");
table.resize(0,3);  // Clear the table by setting the number of rows to 0.

 // Add some data in rows
  
    table.push({1, 2, 3});
    table.push({2, 3, 4});
    table.push({-2,0,12});

// Print the table

table.print();
```

Convert the table to CSV format and print it. A different separator can be supplied to the csv-function for alternative formats. The default is a comma.

```C++

std::cout << table.csv() << std::endl;
```

# Stacks

Stacks operates in the same way as table except that the data pushed or popped can be a matrix of any dimensionalilty.

```C++
matrix stack(10,3,3); // The table T can contain maximally 10 matrices of size 3x3.
stack.resize(0,3,3);  // Clear the stack by setting the number of rows to 0.

stack.push({{1, 2,3},{4, 5, 6},{7, 8, 9}}); // Push a matrix on the stack

matrix sub(3,3);
sub.pop(stack); // Pop the matrix from the stack again and place it into sub
```

