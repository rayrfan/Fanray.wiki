Your uploaded images are saved in one of two places either on the File System or Azure Blob Storage. This choice can be configured in the `appsettings.json`.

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

If you use File System, all files will be saved in the `wwwroot > media` folder. 

You can experiment Blob Storage locally by using a free Microsoft tool [Azure Storage Explorer](https://azure.microsoft.com/en-us/features/storage-explorer/).

The specific path structure is application specific. For the Blog application, it uses the following convention `{app}/{year}/{month}/{sizePath}`, for example `https://localhost:44381/media/blog/2019/06/md/autumn.jpg`.

The file name preserves the original file name, and if there is file name collision a new file name is created by attaching hyphen and a number, see [[SEO Friendly URLs]] for details.