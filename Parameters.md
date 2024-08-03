Parameters in Ikaros can be numbers, strings, boolean, matrices or rate.

## number

A number parameter defines a numerical value to be used in a module. Numbers are stored internally as double. A number parameter is defined in the following way in a class file:

```xml
<parameter name="param" type="number" default="3.14" description="a parameter named param that holds a numerical value" />
```

The parameter is set in the module element in a group file:

```xml
<module name="mymodule" param="123.45 />
```

To access the parameter in code first define a paramater in the module class  then bind it to the value in the group file in the Init function:
```C++
parameter p; // In the class declaration

Bind(p, "param"); // In the Init-function

std::cout << p << std::endl; // In the Tick-function; would print the value 123.45
```


## rate

## string

## bool

## matrix

