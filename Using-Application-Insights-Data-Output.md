
If you want to output data to application insights, you can use NuGet Package [OpenDotNetDiagnostics.Counters.Sinks.ApplicationInsights](https://www.nuget.org/packages/OpenDotNetDiagnostics.Counters.Sinks.ApplicationInsights) to do so.

For example, this is how it looks like of the memory usage (working set) at the beginning of an application

![image](https://user-images.githubusercontent.com/3674549/229653368-288ad8d3-6de1-45d1-9564-cd67313ad633.png)

And this is another instance of querying the last 24 hours for the working set, get the max value every 30 minutes:

![image](https://user-images.githubusercontent.com/3674549/230657554-e0daa99f-fee7-49c6-be86-673270f4f28e.png)


Here's how to use it.

1. Enable application insights for your application

    * Follow the [documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/app/asp-net-core?tabs=netcorenew%2Cnetcore6) for ASP.NET Core application;
       * Or if you are running a worker - [Application Insights for Worker Service applications (non-HTTP applications)](https://learn.microsoft.com/en-us/azure/azure-monitor/app/worker-service).

    * Configure the instrumentation key or connection string, making sure telemetries are show up for your application.

2. Add NuGet package for the sink

    * Assuming you have already [exposed the endpoint for dotnet-counters](https://github.com/xiaomi7732/DotNetDiagnostics/wiki/Expose-endpoint-for-dotnet-counters), add package by running:

        ```bash
        dotnet add package OpenDotNetDiagnostics.Counters.Sinks.ApplicationInsights --version 1.0.0-beta1
        ```

3. Add the sink in [Program.cs](/xiaomi7732/DotNetDiagnostics/blob/main/examples/WebAPIExample/Program.cs):

    ```csharp
    // Application insights and its sink
    builder.Services.AddApplicationInsightsTelemetry(); // Use `AddApplicationInsightsTelemetryWorkerService();` instead in worker
    builder.Services.AddDotNetCounterApplicationInsightsSink();
    ```

4. Run the application

    It usually takes a couple of minutes for the data to show up.

5. Query the data

    For example, run the following query for `working-set`:

    ```kql
    customEvents
    | where name == "OpenDotnetDiagnosticsCounter"  // All dotnet-counter events are named `OpenDotnetDiagnosticsCounter`
    | extend Value_ = todouble(customMeasurements.Value)
    | extend DisplayName_ = tostring(customDimensions.DisplayName)
    | where DisplayName_ == "Working Set"   // Focus on 1 counter at a time
    | order by timestamp desc
    | project timestamp, DisplayName_, Value_   // Project fields to prepare for rendering the chart
    | render timechart                          // Render a timechart
    ```
