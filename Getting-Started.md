# Logging Model

![Logging Model](https://kubernetes.io/images/docs/user-guide/logging/logging-from-application.png)

We use the model from: [Exposing logs directly from the application](https://kubernetes.io/docs/concepts/cluster-administration/logging/).

# Walkthrough
_// The following instructions are subject to be changed._

### Goal
Build an ASP.NET Core application that sends diagnostics data, including Kubernetes properties, to azure protal. The application will be containerized and hosted on Azure Container Service. The cluster in the Azure Container Service will be managed by Kubernetes.

### Build the application
1. Follow [the instruction here](https://github.com/Microsoft/ApplicationInsights-aspnetcore/wiki/Getting-Started-with-Application-Insights-for-ASP.NET-Core) to create a ASP.NET Core application, with Application Insights enabled.

2. Add to nuget package: Microsoft.ApplicationInsights.DependencyCollector, you will need 2.4.0-beta1 or newer:
```
    PM> Install-Package Microsoft.ApplicationInsights.DependencyCollector -Version 2.4.0-beta1 -Pre
```
3. Add to nuget package: Microsoft.ApplicationInsights.AspNetCore.Kubernetes

```
    //TODO: Add the nuget package when its published
```

4. Enable dependency collector in Configure() method of Startup.cs, we will remove the requirement for this later:

```csharp
    public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
    {
        loggerFactory.AddConsole(Configuration.GetSection("Logging"));
        // ...
        // Append the following line of code.
	new DependencyTrackingTelemetryModule().Initialize(TelemetryConfiguration.Active);
    }
```

5. Enable K8s telemetry initializer in ConfigureService() method:
```
        public void ConfigureServices(IServiceCollection services)
        {
            // ...
            // Enable K8s
            services.EnableK8s();
        }
```
