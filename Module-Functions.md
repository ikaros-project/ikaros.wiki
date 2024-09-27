This a list of functions in the Module class that can be called from a module that  interacts wit the kernel. (If you feel the need to call kernel functions directly you are probably doing it wrong).

Print messages or request the kernel terminates:

```C++
    bool Notify(int msg, std::string message, std::string path=""); // Print a message and optionally send it to a message to the kernel

    bool Print(std::string message);
    bool Warning(std::string message);
    bool Debug(std::string message);
    bool Trace(std::string message);
```

Get timing information:

```C++
  tick_count GetTick();
    double GetTickDuration();
    double GetTime();
    double GetRealTime();
    double GetNominalTime();
    double GetLag();
```