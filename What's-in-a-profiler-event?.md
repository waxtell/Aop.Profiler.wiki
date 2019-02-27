You decide!  You may provide a bit mask of the following options when configuring your adapter:
``` csharp
    [Flags]
    public enum CaptureOptions
    {
        StartDateTimeUtc = 1,
        EndDateTimeUtc = 2,
        Duration = 4,
        SerializedInputParameters = 8,
        SerializedResult = 16,
        ThreadId = 32,
        MethodName = 64,
        DeclaringTypeName = 128,
        Succinct = DeclaringTypeName | MethodName | Duration,
        Default = StartDateTimeUtc | EndDateTimeUtc | Duration | MethodName | DeclaringTypeName,
        Verbose = StartDateTimeUtc | EndDateTimeUtc | Duration | SerializedInputParameters | SerializedResult | ThreadId | MethodName | DeclaringTypeName
    }
}
```
Or, in the absence of a specification, the "Default" collection of data points is provided.  Profiler events are simply dictionaries that contain the key/value pairs as directed by the bit mask.