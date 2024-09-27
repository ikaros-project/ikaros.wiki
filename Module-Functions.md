This a list of functions in the Module class that can be called from a module that  interacts wit the kernel. (If you feel the need to call kernel functions directly you are probably doing it wrong).

Print messages or request the kernel terminates:

```C++
    bool Notify(int msg, std::string message, std::string path=""); // Print a message and optionally send it to a message to the kernel

    bool Print(std::string message); // Print a message to the log
    bool Warning(std::string message); // Print a warning to the log
    bool Debug(std::string message); // Print a debug message to the log
    bool Trace(std::string message);  // Print a trace message to the log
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