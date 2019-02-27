``` csharp
private static void LeanHandler(IDictionary<string, object> @event)
{
    Console.WriteLine("----------------------");

    foreach (var key in @event.Keys)
    {
        Console.WriteLine("{0}:{1}", key, @event[key]);
    }
}

var processor = Process.Lean(LeanHandler);
```