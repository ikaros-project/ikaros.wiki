Some additional matrix functions are listed here.

# Temporal functions

Every matrix has a function called last() that gives the value of the matrix from the previous iteration of ikaros, i.e., the last tick. This function can only be used in the Tick function of a module. This makes it unnecessary to add custom code to save the last value, for example to see if it has changed between ticks. This function is typically used on matrices that represent inputs to a module.

```C++
Tick()
{
   matrix L;
   L = M.last();  /// Assuming M is a member of the module object

   if(M != M.last())
   {
       std::cout << "M has changed since last tick" <<< std::endl;
   }
}
```

# Checking if anything is connected to an input.

When a matrix is used as an input to a module, it is possible to test if it is connected using the connected-function:

```C++
if(input.connected())
{
       std::cout << "The input is connected" <<< std::endl;
}
```

Since an unconnected input is represented by a matrix with rank 0. This is equivalent to test that the matrix is not empty. Note that it is allowed to try to loop over an empty matrix so the test may not alway be necessary.
