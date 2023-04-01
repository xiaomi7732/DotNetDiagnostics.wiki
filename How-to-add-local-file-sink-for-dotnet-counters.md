Adding a local file sink is easy. Follow the instructions to [expose the `dotnet-counters`](https://github.com/xiaomi7732/DotNetDiagnostics/wiki/Expose-endpoint-for-dotnet-counters) endpoint, then:

1. Add NuGet package for the sink:
    * [OpenDotNetDiagnostics.Counters.Sinks.LocalFile](https://www.nuget.org/packages/OpenDotNetDiagnostics.Counters.Sinks.LocalFile)

1. Add code to enable the sink:

    ```csharp
    ...
    builder.Services.AddDotNetCounters();
    // Add the local file sink.
    builder.Services.AddDotNetCounterLocalFileSink();
    ```

    See [Program.cs](https://github.com/xiaomi7732/DotNetDiagnostics/blob/main/examples/WebAPIExample/Program.cs) for an example.

1. Run the application, invoke the endpoint, and look for the output.
    * By default, the output will be there under `%tmp%` of your system.
    * For more details about the output, refer to [Counters Local File Sinks: how to get file from App Service](https://github.com/xiaomi7732/DotNetDiagnostics/wiki/Counters-Local-File-Sinks---how-to-get-file-from-App-Service).