``` csharp
IThingToProfile adaptedInstance = adapter.Adapt(new ThingToProfile());
```
Once you have created the adapter, you may "adapt" as many instances as you wish.  Providing the Adapt method allows the adapter and the adapted instances to have separate lifetimes.
