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
r.push(0, 5);
r.push(2, 4);

for(; r.more(); r++)
   std::cout << r << std::endl;
``

Example: print numbers 0 to 4.

```C++
for(range r=range(0,5);r.more();r++)
   std::cout << r << std::endl;
```


