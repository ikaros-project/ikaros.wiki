The sizes of outputs in a _group_ are calculated automatically based in the connections to it and should not be set explicitly.

Outputs from a _module_ are declared in the class file for the module.

```xml
<output name="OUTPUT" description="My output" size="10" />
```
An output has the following attributes: name, description, size.

## name

The name of the output.

## description

A text description used for documentation.

## size

The size attribute sets the dimensions of the output. The value for this attribute can be a single value, an array of values for a multidimensional output, or an expressions that calculates the output size.


```xml
size = "10"           fixed single dimension output
size = "3,4"          fixed 3x4 matrix as output
size = "@s"           size set from parameter s
size = "@y,@x"        size set from parameters x and y
size = "INPUT.size"   size set from an input called INPUT
size = "INPUT.size_x" size set from an input called INPUT
size = "@s*2+1"       size set from mathematical expression
```

To access an output in the code first declare it as a matrix in the class for the module:

```C++
matix output;
```

Then Bind it to the actual output in the Init-function:

```C++
Bind(output, "OUTPUT"); // input is the name of the member variable and "OUTPUT" is the name in the class file.
```

The dimension of an input matrix is set during start-up and can be checked as normal for matrices in ikaros.

