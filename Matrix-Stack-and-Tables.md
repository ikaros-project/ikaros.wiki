Matrices can be put into a stack using the function push() and removed with the function pop().

To define a table there rows are added one by one, first declare a matrix that will fit all the rows, then use push to add each row.

```C++
    matrix T(10,3); // The table T can contain maximally 10 rows with 3 columns each.
    T.resize(0,3);  // Clear the table by setting the number of rows to 0.

   // Define a number or arrays am b, and c:

    matrix a = {1, 2, 3};
    matrix b = {2, 3, 4};
    matrix c = {7, 6, 5};

   // Pus the first two rows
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