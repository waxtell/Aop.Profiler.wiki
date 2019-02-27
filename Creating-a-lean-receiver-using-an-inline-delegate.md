``` csharp
var processor = Process
                    .Lean
                    (
                        @event =>
                        {
                            Console.WriteLine("----------------------");

                            foreach (var key in @event.Keys)
                            {
                                Console.WriteLine("{0}:{1}", key, @event[key]);
                            }
                        }
                    );
```
