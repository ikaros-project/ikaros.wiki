This a list of functions in the Module class that can be called from a module that  interacts wit the kernel. (If you feel the need to call kernel functions directly you are probably doing it wrong).

Bind is used to get parameters as well as inputs and outputs:

```C++
    void Bind(parameter & p, std::string n);
    void Bind(matrix & m, std::string n);
```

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
  tick_count GetTick(); // Get the current tick
    double GetTickDuration(); // Get the tick duration set during start-up
    double GetTime(); // Get the time since start in decimal seconds; the results depends on the run mode
    double GetRealTime(); // Get the (actual) real time since start-up
    double GetNominalTime(); // Get the time since start-up if timing was perfect
    double GetLag(); // Get the lag compared to perfect timing
```

In general GetTime() should be used by modules rather than GetRealTime() or GetNominalTime(). The GetTime() function returns the real-time in real-time mode and the nominal time in play or fast-forward mode.

GetRealTime() can be used in modules that need to compensate for the fact that Tick() does not necessarily run exactly on time.

GetNominalTime() is useful for audio modules that fill an audio buffer based on with the same data even if the execution time is slightly delayed. This secures a correct auidio streem even if the timing is not perfect.

