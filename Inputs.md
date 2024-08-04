Inputs to a module are declared in the class file for the module.

```xml
<input name="INPUT" description="My input" />
```
An input has the following attributes: name, description, flatten (optional).

## name

The name of the input.

## description

A text description used for documentation.

## flatten

The flatten attribute is optional and if set to true all connections to this input are flattened into a single row. This is useful when the organization of the input values does not matter.

```xml
<input name="INPUT" description="My input" flatten ="true" />
```

To access an input in the code first declare it as a matrix in the class for the module:

```C++
matix input;
```

Then Bind it to the actual input in the Init-function:

```C++
Bind(input, "INPUT"); // input is the name of the member variable and "INPUT" is the name in the class file.
```


To check if an input is connected use this:

```C++
if(input.connected())
{
   // Do stuff
}
```


The dimension of an input matrix is set during start-up and can be checked as normal for matrices in ikaros.

