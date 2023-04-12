Welcome to the DotNetDiagnostics wiki!

## Understand different parts in this project

### Pipeline

* An infrastructure from **inputting**, **processing** to **outputting** the result.
![image](https://user-images.githubusercontent.com/3674549/231311829-9900e9d5-fd81-42e1-820f-e3b87f4de535.png)

* One pipeline will be responsible for controlling all aspects of a dotnet tools. For example, a pipeline for `dotnet-counters`.

### Triggers

* A mean for the pipeline to start processing. For example, `process startup trigger for dotnet-counters` enables `dotnet-counters` at the beginning of the application.
* An http endpoint could be treated as a special case of a manual trigger.
* A pipeline can have multiple triggers.
* Triggers are easy to extend to hook up with other systems - alert trigger for example.

### Sinks
* A destination for the data. For example, `Application Insights sink for dotnet-counters` holds the metrics in `Application Insights`.
* Multiple sinks could be configured to work simultaneously.
* Sinks are easy to extend to output data to other systems - Elastic Search for example.

### Job dispatchers/matcher runners

* For scaled applications that has more than 1 instances, an external mechanism is needed to decide which instance get the job to run, and job dispatcher and the counterpart matcher runner is designed to work in that scenario.

* For example, the `AzureBlobJobDispatcher` allows dispatch the jobs to an Azure Storage. See [How to run dotnet counters in multiple instances
](/xiaomi7732/DotNetDiagnostics/wiki/How-to-run-dotnet-counters-in-multiple-instances) for more details.

### Build up the pipeline

We use dependency injects to putting up the pipeline by code, for example:

```csharp
builder.Services.AddDotNetCounters()  // Start the builder for the pipeline
    .WithProcessStartTrigger()        // Add a trigger to enable dotnet-counters at the beginning of the application
    .WithAzureBlobJobDispatcher()     // Add job dispatcher so that it will work in multiple-instance environment
    .WithLocalFileSink()              // Add a sink of local file
    .WithAzureBlobSink()              // Add a sink of Azure Blob
    .WithApplicationInsightsSink()    // Add a sink of Application Insights.
    .Register();                      // Register it.

// Register services for Application Insights, this is required for the app insights sink to work.
builder.Services.AddApplicationInsightsTelemetry();
var app = builder.Build();
...
app.MapDotNetCounters("/dotnet-counters");  // Expose the manual trigger
app.Run();
```

And that builds a pipeline like this:

![image](https://user-images.githubusercontent.com/3674549/231313402-528508c5-0233-44eb-8d67-5d94b8bc586d.png)

For more details about how to use it, check out the wikis below:

## Diagnostics Tools Pipeline

### [Expose endpoint for dotnet-counters](https://github.com/xiaomi7732/DotNetDiagnostics/wiki/Expose-endpoint-for-dotnet-counters)

## Sinks

### [DotNet Counters Local File Sink](https://github.com/xiaomi7732/DotNetDiagnostics/wiki/How-to-add-local-file-sink-for-dotnet-counters)
* [Get the csv file for analysis from Azure Web Apps](./Counters-Local-File-Sinks:-how-to-get-file-from-App-Service)

### [Using Azure Blob for DotNet Counters Data File Output](https://github.com/xiaomi7732/DotNetDiagnostics/wiki/Using-Azure-Blob-for-Data-File-Output)

### [Using Application Insights for DotNet Counters](https://github.com/xiaomi7732/DotNetDiagnostics/wiki/Using-Application-Insights-Data-Output)

## Dispatchers

### JobDispatcher.AzureBlobs
* [How to run dotnet counters in multiple instances](/xiaomi7732/DotNetDiagnostics/wiki/How-to-run-dotnet-counters-in-multipe-instances)