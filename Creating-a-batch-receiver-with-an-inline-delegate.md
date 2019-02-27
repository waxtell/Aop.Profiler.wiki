``` csharp
var processor = Process
                    .Batch
                    (
                        queue =>
                        {
                            return
                                Task
                                    .Run
                                    (
                                        () =>
                                        {
                                            foreach (var @event in queue)
                                            {
                                                Console.WriteLine("----------------------");

                                                foreach (var key in @event.Keys)
                                                {
                                                    Console.WriteLine("{0}:{1}", key, @event[key]);
                                                }
                                            }
                                        }
                                    );
                        }, 
                        10, // batch size
                        TimeSpan.FromSeconds(10),  // wake interval
                        1000 // max queue size
                    );
````