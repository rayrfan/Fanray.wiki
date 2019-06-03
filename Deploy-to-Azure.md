- [Create Resources](#create-resources)
- [Connection String](#connection-string)
- [Additional Resources](#additional-resources)
- [Deployment](#deployment)

## Create Resources

To deploy Fanray to Azure App Services, at a minimum you need

- **Azure App Service**
- **SQL Database**

Go to Azure Portal, click on New and choose **Web App + SQL template** will create these. Note you will also end up creating a Resource Group, Service Plan and SQL Server through this process.

Here is a screen shot of mine afterward, you can name the resources anything.

![](img/Azure-Resources.png)

## Connection String

After creating the resources, go to your App Service > Application settings, under Connection strings there should be an entry named “**defaultConnection**” created for you and it points to the SQL server and database you just created.

![](img/Azure-defaultconnection.png)

## Additional Resources

**Storage Account** and **Application Insights** are not required, but I recommend them.

Fanray can use Azure Blob storage to store uploaded files and log to Application Insights in addition to log files. These can be configured in `appsettings.Production.json`.

After creating these two resources, add your Application Insights Instrumentation Key and Blob storage connection string to your App Service App settings.

![](img/Azure-blob-connstr-appinsights-key.png)

## Deployment

There are many ways to deploy your code to Azure, here is my setup.

![](img/Deployment.png)

I develop locally using Visual Studio > I push my commits to GitHub > GitHub deploys my changes to a Staging slot of my Azure AppService > If everything goes right, I swap Production and Staging.

On the other hand if I encounter an issue or want to test something quick, I deploy direct from Visual Studio to Staging.

Here are a couple of articles for your references.

- [Publish a Web app to Azure App Service using Visual Studio
](https://docs.microsoft.com/en-us/visualstudio/deployment/quickstart-deploy-to-azure?view=vs-2019)
- [Deploy GitHub source code repositories to an Azure App Service](https://blogs.msdn.microsoft.com/benjaminperkins/2017/05/10/deploy-github-source-code-repositories-to-an-azure-app-service/)
