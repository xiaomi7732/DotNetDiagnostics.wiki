If you want to store data files in external storage, Azure Blob can be a good and relatively cheap option. You can use the [OpenDotNetDiagnostics.Counters.Sinks.AzureBlob](https://www.nuget.org/packages/OpenDotNetDiagnostics.Counters.Sinks.AzureBlob) NuGet package to output `dotnet-counters` data to a designated Azure Blob storage. Here are the steps to use it:

## Authentication and Authorization

First, decide how to authenticate to Azure Storage. Two approaches are supported today:

    1. Connection string - Sets a connection string to the Azure Blob Storage. It's easy to use, but not as secure.
    2. Passwordless - Uses `DefaultAzureCredential` for authorization. It's more secure but has a bit of a learning curve.

We will use connection string in this post for simplicity and later show how to use passwordless authorization. If you prefer to follow an example, check out [here](/xiaomi7732/DotNetDiagnostics/tree/main/examples/WebAPIExample).

### Using connection string

1. Configure authentication/authorization to write to Azure Blob

    In the configuration file, for example, [appsettings.json](https://github.com/xiaomi7732/DotNetDiagnostics/blob/3b01547e4f1d6d7b0347f2fda92c40c01f5cbf9d/examples/WebAPIExample/appsettings.Development.json#L15), add the connection string as shown below:

    ```jsonc
    "DotNetCounterAzureBlobSink": {
      "ConnectionString": "Your-connection-string-for-Blob-Storage-Portal"
    }
    ```

    Other common providers for configuration will work too. For example, you can put this configuration in the portal for deployed applications with the same effect:

    ```shell
    DotNetCounterAzureBlobSink__ConnectionString = "Your-connection-string-for-Blob-Storage-Portal"
    ```

1. Add the NuGet package
    * Assuming you have already [exposed the endpoint for dotnet-counters](https://github.com/xiaomi7732/DotNetDiagnostics/wiki/Expose-endpoint-for-dotnet-counters), add the package `OpenDotNetDiagnostics.Counters.Sinks.AzureBlob` by running:

    ```shell
    dotnet add package OpenDotNetDiagnostics.Counters.Sinks.AzureBlob --version 1.0.0-beta1
    ```

1. Enable the sink as shown in the [example code]([/examples/WebAPIExample/Program.cs](https://github.com/xiaomi7732/DotNetDiagnostics/blob/3b01547e4f1d6d7b0347f2fda92c40c01f5cbf9d/examples/WebAPIExample/Program.cs#L9)):

    ```csharp
    ...
    builder.Services.AddDotNetCounterAzureBlobSink();
    ...
    ```

1. Run your application.

    When it succeeds, you will see `dotnet-counter` files show up in the Azure Storage:

    ![image](https://user-images.githubusercontent.com/3674549/229640128-abb293ec-0519-4913-9e44-49b7834c525f.png)

### Using Passwordless

1. We leverage `DefaultAzureCredential` to provide passwordless solution for authenticating/authorization. That means, any credential that is supported by the `DefaultAzureCredential` is also supported by the Azure Blob sink. For more details, refer to [Authenticate to Azure and authorize access to blob data](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-quickstart-blobs-dotnet?tabs=net-cli%2Cmanaged-identity%2Croles-azure-portal%2Csign-in-azure-cli%2Cidentity-visual-studio#authenticate-to-azure-and-authorize-access-to-blob-data).

1. In our example code, we used the Azure CLI credentials. Here's a quick description of the steps:

    1. Follow the steps to grant `Storage Blob Data Contributor` role to the credential you are going to use. In our case, it is our developer account.

    2. Use a configuration like this:

        ```jsonc
        "DotNetCounterAzureBlobSink": {
          "ServiceUri": "https://yourtargetblob.blob.core.windows.net/"
        }
        ```
        
    3. Login locally using Azure CLI:

        ```shell
        az login
        ```

    4. Run the application.


1. It is also very common to use Managed Identity for the deployed application. It is almost the same except:

    1. The service principal in the role assignment step above needs to go to the managed identity.
   
    2. For User-Assigned managed identity, you will need to specify the managed identity client id:

        ```jsonc
        "DotNetCounterAzureBlobSink": {
          "ServiceUri": "https://yourtargetblob.blob.core.windows.net/",
          "ManagedIdentityClientId": "the-managed-identity-client-id"
        }
        ```

    3. Do NOT forget the assign the identity to the application you deployed.
