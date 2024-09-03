## Timing

Ikaros can run in either real-time mode or simulated real-time mode.

The timing is set by the *real-time* flag together with the desired *tick_duation*. Tick_duration defaults to 1&nbsp;s.

All times are set in seconds as a double.



The following functions should be used for all timing calculations and work both in real-time and simulated time.

 Function | return type |Real-time | Simulated time  |
| ----|----|----|----|
| GetTick() | tick_count  |tick | tick |
| GetTickDuration() | double  | tickduration | tickduration
| GetTime() | double  | GetRealtime() | tick * tickduration
| GetRealTime() | double  | timer.GetTime() | tick * tickduration
  GetNominalTime() | double | tick * tickduration | tick * tickduration 
| GetLag()  | double  | tick * tickduration - timer.GetTime() | 0


GetLag() returns the lag at the time of calling and can be used to adjust for jitter within a module. It is not necessarily the same as the *lag* value in the kernel.

On Mac OS the timing error is below 0.2 microseconds in real-time mode.