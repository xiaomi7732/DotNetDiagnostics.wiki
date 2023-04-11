By default, a random instance will pick up the request to enable/disable `dotnet-counters`. If you want to pick a specific instance, job dispatchers are required. Here's a description of how it works:

![image](https://user-images.githubusercontent.com/3674549/231308958-309025f1-1cab-43c8-b110-241a4aeaa9af.png)


Assuming there are 2 identical instances running, there are environment variables of `computerName` to identify them. Both of them have an http endpoint exposed at `/dotnet-counters`.

* When a PUT request is sent to a random instance for dotnet-counters like this:

    * PUT https://yourwebsite.com/dotnet-counters

    ```json
    {
        "isEnabled": true,
        "invokingSecret": "1111",
        "envVarFilters": {
            "computerName": "instance1"
        }
    }
    ```
    It will:

    1. Check to see if the current instance is the target one. If it is, the job will be executed immediately.

    2. If it isn't, a job will be dispatched when the dispatcher exists.

        1. To register a dispatcher, for example: [OpenDotNetDiagnostics.JobDispatchers.AzureBlob](https://www.nuget.org/packages/OpenDotNetDiagnostics.JobDispatchers.AzureBlob), add the NuGet package by running:

            ```shell
            dotnet add package OpenDotNetDiagnostics.JobDispatchers.AzureBlob --prerelease
            ```
        1. Add the code:

            ```csharp
            builder.Services.AddDotNetCounters()
                .WithAzureBlobJobDispatcher()   // Register the dispatcher as well as the runner
                .WithAzureBlobSink()
                .Register();
            ```
            See [Program.cs](https://github.com/xiaomi7732/DotNetDiagnostics/blob/main/examples/WebAPIExample/Program.cs) for a full example.

        1. Configure it:

            ```jsonc
            {
                ...
                "DotNetCounters": {
                    "Jobs":{
                        "AzureBlob":{
                            // So that the job file will be created/consumed in this storage.
                            "ServiceUri": "https://thisblobname.blob.core.windows.net/"
                        }
                    }
                }
                ...
            }
            ```

            Check out [AzureBlobJobOptions.cs](https://github.com/xiaomi7732/DotNetDiagnostics/blob/main/src/DotNet.Diagnostics.JobDispatchers.AzureBlob/AzureBlobJobOptions.cs) for options available.

        1. Deploy the application.

    3. When a job is dispatched, a file will be created; And when is has been picked up by any instance, the file will be removed.

        ![image](https://user-images.githubusercontent.com/3674549/231309241-f81d8a76-d33c-48ab-bd4d-b230b3cac1be.png)