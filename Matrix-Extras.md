Some additional matrix functions are listed here.

# Temporal functions

Every matrix has a function called last() that gives the value of the matrix from the previous iteration of ikaros, i.e., the last tick. This function can only be used in the Tick function of a module. This makes it unnecessary to add custom code to save the last valu, for example to se if it has changed between ticks.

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