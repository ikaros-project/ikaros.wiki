A module in ikaros is defined in two files, a C++ file that contains the code for the module and a class file that defines the interface to ikaros.

This example describes a minimal module class that demonstrates some basic aspects of ikaros modules.

## Minimal class file

The file below describes a minimal class file the declares one input, one output and three parameters. The input and outputs are named INPUT and OUTPUT buth they can be named anything. By convention, inputs and outputs are named with capital letters. This file should be saved as "MyModule.ikc".

```xml
<class name="MyModule">
      <input name="INPUT" description="The input to the module names INPUT" />
      <output name="OUTPUT" size="10" description="The output from the module names OUTPUT" />
      <parameter name="alpha" type="number" default="42" description="This is a numerical parameter" />
      <parameter name="beta" type="string" default="abc" description="This is a string parameter" />
      <parameter name="gamma" type="bool" default="false" description="This is a boolean parameter" />
</class>
```

## Minimal C++ file

Below is an example of a minimal C++ file for the class file above. This file should be saved as "MyModule.cc". The code defines the class for the module and memebrs for the input, output and parameters. Every module also need an Init and a Tick function. The Init-function is called once during start-up and Tick is called repeatedly while Ikaros is running. 
```C++
#include "ikaros.h"

using namespace ikaros;

class MyModule: public Module
{
    parameter alpha;
    parameter beta;
    parameter gamma;
    matrix input;
    matrix output;

    void Init()
    {
        Bind(input, "input");
        Bind(output, "output");
        Bind(alpha, "alpha");
        Bind(beta, "beta");
        Bind(gamma, "gamma");
    }

    void Tick()
    {
    if(input.connected())
           std::cout << "The input is connected" << std::endl;

        if(gamma)
           output.copy(input); // Copy the input to the output if gamma is true (assuming the input fits in the output)
    }
};

INSTALL_CLASS(MyModule)
```
