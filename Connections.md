Assume the module A has an output with three dimension of sizes 3, 5, and 5.

## Full Specification of Ranges in Connections

We connect the output A.OUTPUT to an input of module B called B.INPUT:

```xml
<connection 
    source = "A.OUTPUT[0:3][0:5][0:5]"
    target = "B.INPUT[0:3][0:5][0:5]" 
/>
```

This will copy the full output of A to B.

## Implicit Specification of Ranges in Connections

When no ranges are specified, the range of the target will be that of the output which will also be used by the input.

```xml
<connection 
    source = "A.OUTPUT" 
    target = "B.INPUT" 
/>
```



This is equivalent to the full specification above.

## Copying Parts of an Output

To copy a smaller part of the output to an input, a smaller range can be specified:

```xml
<connection 
    source = "A.OUTPUT[1][2:5][0:5]" 
    target = "B.INPUT[2][0:3][0:5]" 
/>
```

This will only copy a part of the output matrix. The ranges for the source and target need not be the same. If the source and target range do not contain the same number of elements, the copying will stop once the smaller range has been exhausted. The result may not be what you expected. For example, in the case below, all the data in the output will be copied to the row at [0][0] in the INPUT:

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

# Unequal matrix dimensions

The dimensionality of the output and input need not be the same. Below, the input has is two-dimensional and the output is three-dimensional and the connection picks out a submatrix of the output matrix.

```xml
<connection 
    source = "A.OUTPUT[2][0:5][0:5]"
    target = "B.INPUT[0:5][0:5]" 
/>
```

Another example would be to flatten the output and putting it in a single row:

```xml
<connection 
    source = "A.OUTPUT[2][0:5][0:5]"
    target = "B.INPUT[0:25]" 
/>

```
## Partial Specification of Source Ranges

It is possible to only supply empty brackets for some of the dimensions. This will automatically fill in the full range for that dimension.

```xml
<connection 
    source = "A.OUTPUT[2][0:5][0:5]"
    target = "B.INPUT[0:25]" 
/>
```

Here, the full first dimension is copied and only the range 2:4 for the second and the full final dimension. This is equivalent to writing, that is, the empty brackets are filled in with the total size for that dimension:

```xml
<connection 
    source = "A.OUTPUT[0:3][2:4][0:5]" 
    target = "B.INPUT"
/>
```

The input is set to the resulting sizes but starting each dimension at 0, thus, this is equivalent to:


```xml
<connection 
    source = "A.OUTPUT[0:3][2:4][0:5]" 
    target = "B.INPUT[0:3][0:2][0:5]"
/>
```

A special case occurs when only a single index is used for a dimension. In This case, the dimension of the INPUT will be reduced. For example:


# Rules for implicit range specifications

The rules for implicit source and target ranges are complicated but in most cases the result is what you would expect so it is not necessary to understand these rules in detail in most case.

For sources:

1. When the number of dimensions specified are lower than that of the source, empty brackets will be implicitly added for the missing dimensions. (e.g. OUTPUT = OUTPUT [] = OUTPUT[][] = OUTPUT[][][] for an output of three dimensions; OUTPUT[1][2] = OUTPUT[1][2][] etc).

2. The empty ranges are filled in with the full range of that dimension (e.g. OUTPUT[][][] = OUTPUT[0:3][2:4][0:5] in the example).

For targets:

1. If no ranges are specified, i.e., there are no brackets, the input will get the full _size_ of the ranges of the connected output (e.g. INPUT = INPUT[0:3][2:4][0:5] in the example. The target ranges will always start at  for each dimension if not specified).

2. If some empty ranges are specified with empty brackets their ranges will be calculated form the source in the following way:

2a. If a dimension of the source contains a single index, this dimension is omitted for this calculation. (e.g. for OUTPUT[0:3][3][0:5] the ranges that are used will be [0:3][0:5]).

2b. The target ranges are filled in from left to right from the source. For the final target range will receive the range [0:_n_] where _n_ is the product of the sizes of the remaining source ranges.

## Examples

```
OUTPUT[2] => OUTPUT[2][:5][:5] => INPUT = INPUT[:5][:5]
OUTPUT[2] => OUTPUT[2][:5][:5] => INPUT[][] = INPUT[:5][:5]
OUTPUT[2] => OUTPUT[2][:5][:5] => INPUT[] = INPUT[:25]

OUTPUT[][2:4][0:3] => OUTPUT[0:3][2:4][0:3] => INPUT = INPUT[0:3][0:2][0:2]
OUTPUT[][2:4][0:3] => OUTPUT[0:3][2:4][0:3] => INPUT[] = INPUT[0:12]
OUTPUT[][2:4][0:3] => OUTPUT[0:3][2:4][0:3] => INPUT[][] = INPUT[[0:3][0:4] ***** MERGING THE FINAL DIMENSIONS ****
OUTPUT[][2:4][0:3] => OUTPUT[0:3][2:4][3:5] => INPUT[][][] = INPUT[0:3][0:2][0:2]
OUTPUT[][2:4][0:3] => OUTPUT[0:3][2:4][3:5] => INPUT[][][] = INPUT[1][0:2][0:2]
OUTPUT[][2:4][0:3] => OUTPUT[0:3][2:4][3:5] => INPUT[0][][] = INPUT[0][0:3][0:4]
OUTPUT[][2:4][0:3] => OUTPUT[0:3][2:4][3:5] => INPUT[][1][] = INPUT[0:3][1][0:4] *** WHY WOULD YOU DO OTHIS? ***
OUTPUT[][2:4][0:3] => OUTPUT[0:3][2:4][3:5] => INPUT[][][][] = ERROR
OUTPUT[][2:4][0:3] => OUTPUT[0:3][2:4][3:5] => INPUT[2][][][] = INTPUT[0:3][0:2][0:2] = OK
```

