``` csharp
IThingToProfile proxy = new PerInstanceAdapter<IThingToProfile>(processor));
```
Of course you will want to replace IThingToProfile with your interface.  You will also need to provide a processor!

All methods and actions specified in IThingToProfile will be profile.