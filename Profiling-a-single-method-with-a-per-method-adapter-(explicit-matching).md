``` csharp
var adapter = new PerMethodAdapter<IThingToProfile>(processor)
                    .Profile(x => x.MethodToProfile(42, "I <3 Aop.Profiler!"));
```
Only invocations to "MethodToProfile" that match the provided parameter values will be profiled.