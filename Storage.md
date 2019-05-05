# Storage

Your uploaded images are resized and then saved in one of two places either on the file system or Azure Blob Storage.

If you want to have as few external services as possible or one day zip up your website and have all images that come with it, use the file system.  But if you want these images off to a separate domain, I recommend Azure Blob Storage.

The choice can be configured in the appsettings.json

```javascript
 "AppSettings": { 
   // Media file storage, "FileSystem" or "AzureBlob" 
   // "FileSystem": the files uploaded will be stored on the file system 
   // "AzureBlob": the files uploaded will be stored in Azure Blob Storage 
   "MediaStorageType": "FileSystem", 
   // File upload folder 
   // For FileSystem, it's a folder created in wwwroot 
   // For AzureBlob, it's a container created in your Azure storage account 
   "MediaContainerName": "media" 
 },
 "ConnectionStrings": {
    // Azure Blob Storage connection string
    // When in dev, I recommend using Azure Storage Emulator https://docs.microsoft.com/en-us/azure/storage/common/storage-use-emulator
    // It's installed as part of the Azure SDK, windows > search "azure storage emulator" to start it,
    // When deploy to Azure, create this key with real connection string in your App Service > App settings > Connection strings
    // section, as this value will be overriden by that one.
    // Tip: you can use Azure Storage Explorer to manage local or remote azure storages https://azure.microsoft.com/en-us/features/storage-explorer/
    "BlobStorageConnectionString": "UseDevelopmentStorage=true"
  },
```

One tool you need to experiment Blob Storage is to download the Storage Emulator and Explorer, see the link above.