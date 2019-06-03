- [Overview](#overview)
- [Azure App Services](#azure-app-services)
- [Create Resources](#create-resources)
- [Connection String](#connection-string)
- [Additional Resources](#additional-resources)

## Overview

Azure provides many options to host a web application, you can choose whatever works for you. The simplest way may be just to create an [Azure App Service](https://docs.microsoft.com/en-us/azure/app-service/) with a [SQL Database](https://docs.microsoft.com/en-us/azure/sql-database/), see next section for details. As far as deployment itself there are many options too, I mostly deploy from GibHub but sometimes directly from Visual Studio too.

## Azure App Services

Though an App Serice with a SQL Database is all you need to host Fanray, Azure App Services provide you the ability to create Deployment Slots I think is worth taking a look. Deployment Slots help you test out changes before rolling them to your production. Below is my setup and workflow. I have a Production and a Staging slot, and each has their own SQL Database.

![](img/Deployment.png)

I develop and test locally using Visual Studio > I push my commits to GitHub > GitHub automatically deploys my changes to the Staging slot > If everything works right, I swap Production and Staging.

On the other hand if I encounter an issue after deploying to Staging, I develop a fix locally > Then I deploy the attempted fix directly from Visual Studio to Staging for a quick test.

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
