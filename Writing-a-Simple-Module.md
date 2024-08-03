A module in ikaros is defined in two files, a C++ file that contains the code for the module and a class file that defines the interface to ikaros.

This example describes a minimal module class that demonstrates some basic aspects of ikaros modules.

## Minimal class file

The file below describes a minimal class file the declares one input, one output and three parameters. The input and outputs are named INPUT and OUTPUT buth they can be named anything. By convention, inputs and outputs are named with capital letters.

```xml
<class name="MyModule">
   <input name="INPUT" description="The input to the module names INPUT" />
   <output name="OUTPUT" description="The output from the module names OUTPUT" />
   <parameter name="alpha" type="number" default="42" description="This is a numerical parameter" />
   <parameter name="beta" type="string" default="abc" description="This is a string parameter" />
   <parameter name="gamma" type="bool" default="false" description="This is a boolean parameter" />
</class>
```

