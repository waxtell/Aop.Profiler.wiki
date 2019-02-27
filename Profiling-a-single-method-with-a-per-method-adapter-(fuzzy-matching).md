``` csharp
var adapter = new PerMethodAdapter<IThingToProfile>(processor)
                    .Profile(x => x.MethodToProfile(It.IsAny<int>(), It.IsAny<string>()));
```
Configuring the adapter with fuzzy matching will ensure that any invocation of "MethodToProfile" will be profiled.