This is a draft page for how to enable logging for ApplicationInsights.Kubernetes in ASP.NET Core application.

# Enable self-diagnostics

To enable self-diagnostics, configure the console logging to the level of Debug while setting up the WebHost like this:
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
                .ConfigureLogging(f => f.AddConsole(LogLevel.Trace))
                .UseIISIntegration()
                .UseStartup<Startup>()
                .UseApplicationInsights()
                .Build();

            host.Run();
        }
    }
```

When self-diagnostics is enabled, you will see logging being written into the pod logs. You may watch it in the Kubernetes Dashboard like it below:

[[images/self-diag-01.png]]

Or you can fetch the log by calling `kubectl logs <PodName> [ContainerName]`. For example:
```
kubectl logs saars-u-service-20450933-b61w2 saars-webapi
```

// TODO: Add details on why it needs to be done here.