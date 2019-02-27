``` csharp
private static Task BatchHandler(Queue<IDictionary<string, object>> queue)
{
    return 
        Task
            .Run
            (
                () =>
                {
                    foreach (var item in queue)
                    {
                        Console.WriteLine("----------------------");

                        foreach (var key in item.Keys)
                        {
                            Console.WriteLine("{0}:{1}", key, item[key]);
                        }
                    }
                }
            );
}

var processor = Process.Batch(BatchHandler, 10, TimeSpan.FromSeconds(10), 1000);
```