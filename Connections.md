Assume the module A has an output with three dimension of sizes 3, 5, and 5.

# Full Specification of Ranges in Connections

We connect the output A.OUTPUT to an input of module B called B.INPUT:

```xml
<connection 
    source = "A.OUTPUT[0:3][0:5][0:5]" 
    target = "B.INPUT[0:3][0:5][0:5]" 
/>
```

This will copy the full output of A to B.

# Implicit Specification of Ranges in Connections

When no ranges are specified, the range of the target will be that of the output which will also be used by the input.

```xml
<connection 
    source = "A.OUTPUT" 
    target = "B.INPUT" 
/>
```


# Copying Parts of an Output

To copy a smaller part of out output to an input a smaller range can be specified:

```xml
<connection 
    source = "A.OUTPUT[1][2:5][0:5]" 
    target = "B.INPUT[2][0:3][0:5]" 
/>
```

This will only copy a smaller part of the output matrix. The ranges fro the source and target need not be the same. If the source and target range do not contain the same number of elements, the copying will stop once the smaller range has been exhausted. The result may not be what you expected. For example, in the case below, all the data in the output will be copied to the row at [0][0] in the INPUT:

```xml
<connection 
    source = "A.OUTPUT[1][2:5][0:5]" 
    target = "B.INPUT[0][0][0:9999]" 
/>
```

To understand what is happening it is useful to see the ranges of the source and targets as two for-loops that run concurrently while the data is copied.

For the sending module A:

```C
for(i=1; i<=1; i++)
   for(j=2; j<5; j++)
      for(k=0; k<5; k++)
         send OUTPUT(i,j,k) to the INPUT
```

For the receiving module B:

```C
for(i=0; i<1; i++)
   for(j=0; j<1; j++)
      for(k=0; k<9999; k++)
         INPUT(i,j,k) = received data from A
```


Writing a single value [i] as a range is actually short for [i:i+1] as can be seen in the peseudocode above.




This is equivalent to the full specification above.

# Partial Specification of Source Ranges

It is possible to only supply ranges for some of the dimensions:

```xml
<connection 
    source = "A.OUTPUT[][2:4][]" 
    target = "B.INPUT"
/>
```

Here, the full first dimension is copied and only the range 2:4 for the second and the full final dimension. This is equivalent to writing, that is, the empty brackets are filled in with the total size for that dimension:

```xml
<connection 
    source = "A.OUTPUT[0:3][2:4][0:5]" 
    target = "B.INPUT"
/>
```

The input is set to the resulting sizes but staring each dimension at 0, thus, this is equivalent to:


```xml
<connection 
    source = "A.OUTPUT[0:3][2:4][0:5]" 
    target = "B.INPUT[0:3][0:2][0:5]"
/>
```

A special case occurs when only a single index is used for a dimension. In This case, the dimension of the INPUT will be reduced. For example:



