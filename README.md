# Document Intelligence Copy Custom Model

A .NET 8 console application that demonstrates copying a custom Azure AI Document Intelligence (Form Recognizer) model from a source resource to a destination resource.

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- An Azure subscription
- Source and destination Azure AI Document Intelligence resources
- Access keys or credentials for both resources
- The model ID of the custom model to copy

## Configuration

Update `DocumentIntelligenceCopyCustomModel/Version2Service.cs` with your Azure resource values:

- Source and destination endpoint URLs
- Source and destination resource keys
- Source model ID
- Destination resource Azure resource ID, including subscription ID, resource group, and resource name

Example placeholders in the source currently use `your-key`, `your-guid-here`, and `your-resource-group`.

> **Security:** Do not commit real Azure keys or credentials. Prefer environment variables or Azure Key Vault for production applications.

## Build and Run

From the repository root:

```bash
dotnet restore
dotnet build
dotnet run --project DocumentIntelligenceCopyCustomModel
```

## How It Works

1. Creates Form Recognizer clients for the destination and source resources.
2. Requests copy authorization from the destination resource.
3. Starts copying the source custom model using that authorization.
4. The copied model is assigned the model ID returned by the destination authorization response.

## Notes

The source model and destination resource must support model copying, and the copy authorization must identify the destination resource correctly. Copy availability and supported regions depend on your Azure service configuration.

## License

No license is currently specified for this repository.
