# Logging Model

We use the model from: [Exposing logs directly from the application](https://kubernetes.io/docs/concepts/cluster-administration/logging/).

![Logging Model](https://kubernetes.io/images/docs/user-guide/logging/logging-from-application.png)

_Image from: https://kubernetes.io/images/docs/user-guide/logging/logging-from-application.png_


# Walkthrough
_// The following instructions are subject to be changed._

### Goal
Build an ASP.NET Core application that sends diagnostics data, including Kubernetes properties, to azure protal. The application will be containerized and hosted on Azure Container Service. The cluster in the Azure Container Service will be managed by Kubernetes.

### Build the application
1. Follow [the instruction here](https://github.com/Microsoft/ApplicationInsights-aspnetcore/wiki/Getting-Started-with-Application-Insights-for-ASP.NET-Core) to create a ASP.NET Core application, with Application Insights enabled.

2. Add to nuget package: Microsoft.ApplicationInsights.DependencyCollector, you will need **2.4.0-beta1** or newer:
```
    PM> Install-Package Microsoft.ApplicationInsights.DependencyCollector -Version 2.4.0-beta1 -Pre
```
Find the latest package on [nuget.org](https://www.nuget.org/packages/Microsoft.ApplicationInsights.DependencyCollector/).

3. Add to nuget package: Microsoft.ApplicationInsights.AspNetCore.Kubernetes

```
    //TODO: Add the nuget package when its published
```

_Note: There apparently a bug in Visual Studio 2017 that you may need to close and then reopen the solution before intellisense works for the newly added nuget packages._

And add a using to the namespace if it is not there yet:

```csharp
using Microsoft.Extensions.DependencyInjection;
```

4. Enable dependency collector in Configure() method of Startup.cs, we will remove the requirement for this later:

    _Do **NOT** do this step if you are using Microsoft.ApplicationInsights.DependencyCollector **2.4.0-beta2 and above**. It is integrated into the SDK code._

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
```csharp
    public void ConfigureServices(IServiceCollection services)
    {
        // ...
        // Enable K8s
        services.EnableK8s();
    }
```
### Build the container
For example, build the container using the following Dockerfile:
```yaml
# Use the standard Microsoft ASP.NET Core container
FROM microsoft/aspnetcore
 
# Copy our code from the "/src/MyWebApi/bin/Debug/netcoreapp1.1/publish" folder to the "/app" folder in our container
WORKDIR /app
COPY ./bin/Debug/netcoreapp1.1/publish .
 
# Expose port 80 for the Web API traffic
ENV ASPNETCORE_URLS http://+:80
EXPOSE 80
 
# Run the dotnet application against a DLL from within the container
# Don't forget to publish your application or this won't work
ENTRYPOINT ["dotnet", "webapp.dll"]
```
And publish the container registry. For example, to publish to **aikubernetets/netcore-web** (fake name):
```
docker push aikubernetes/netcore-web
```

### Run the applications in Azure Container Service managed by Kubernetes
1. Follow the instructions to create an Azure cluster and verify kubectl works properly: [Get started with a Kubernetes cluster in Container Service](https://docs.microsoft.com/en-us/azure/container-service/container-service-kubernetes-walkthrough).
2. Create a kubernetes deployment using the following spec:
```yaml
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: webapp-deployment
spec:
  replicas: 2
  template:
    metadata:
      labels:
        app: webapp
    spec:
      containers:
        - name: k8s-web
          image: aikubernetes/netcore-web:latest
          ports:
            - containerPort: 80
```

Once the deployment succeeded, we can expose it as a service to make it public:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: webapp-service
  annotations:
    service.beta.kubernetes.io/external-traffic: OnlyLocal
spec:
  ports:
    - name: http-port
      port: 80
      targetPort: 80
  selector:
    app: webapp
  type: LoadBalancer
```

And there you go.
Please feel free to feed us back! Your messages are always welcome!

Here's an example code for **Startup** class:

```csharp
using System;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace Micrsooft.ApplicationInsights.Kubernetes.Example
{
    public class Startup
    {
        public Startup(IHostingEnvironment env)
        {
            var builder = new ConfigurationBuilder()
                .SetBasePath(env.ContentRootPath)
                .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
                .AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)
                .AddEnvironmentVariables();
            Configuration = builder.Build();

            if (env.IsDevelopment())
            {
                builder.AddApplicationInsightsSettings(developerMode: true);
            }
        }

        public IConfigurationRoot Configuration { get; }

        // This method gets called by the runtime. Use this method to add services to the container.
        public void ConfigureServices(IServiceCollection services)
        {
            // Add framework services.
            services.AddMvc();

            // Overwrite the iKey when provided
            string iKeyOverwrite = Configuration["AI_KEY"];
            if (!string.IsNullOrEmpty(iKeyOverwrite))
            {
                Configuration["ApplicationInsights:InstrumentationKey"] = iKeyOverwrite;
            }

            services.AddApplicationInsightsTelemetry(Configuration);

            try
            {
                services.EnableK8s();
            }
            catch (Exception ex)
            {
                Console.WriteLine(ex.Message);
            }
        }

        // This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
        public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
        {
            loggerFactory.AddConsole(Configuration.GetSection("Logging"));
            loggerFactory.AddDebug();

            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
                app.UseBrowserLink();
            }
            else
            {
                app.UseExceptionHandler("/Home/Error");
            }

            app.UseStaticFiles();

            app.UseMvc(routes =>
            {
                routes.MapRoute(
                    name: "default",
                    template: "{controller=Home}/{action=Index}/{id?}");
            });
        }
    }
}
```