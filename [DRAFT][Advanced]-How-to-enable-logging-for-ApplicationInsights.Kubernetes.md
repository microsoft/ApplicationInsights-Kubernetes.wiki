This is a draft page for how to enable logging for ApplicationInsights.Kubernetes in ASP.NET Core application.

Short-hands: configure the console logging to the level of Debug while setting up the WebHost like this:
```csharp
    using Microsoft.Extensions.Logging;
    public class Program
    {
        public static void Main(string[] args)
        {
            var host = new WebHostBuilder()
                .UseKestrel()
                .UseContentRoot(Directory.GetCurrentDirectory())
                // The following line adds a console output for logs >= LogLevel.Debug
                .ConfigureLogging(f => f.AddConsole(LogLevel.Debug))
                .UseIISIntegration()
                .UseStartup<Startup>()
                .UseApplicationInsights()
                .Build();

            host.Run();
        }
    }
```

// TODO: Add details on how to see the logs.

// TODO: Add details on why it needs to be done here.