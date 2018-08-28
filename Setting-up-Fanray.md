## Prerequisite

Fanray v1.1 requires

- [.NET Core 2.1 or later](https://www.microsoft.com/net/download)
- [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)

Any one of the free SQL Server editions, LocalDB, Express, Developer will be sufficient.  Fanray can work with other databases like Sqlite but it officially supports SQL Server.

## Start running

Clone the repo, then run from either [Visual Studio 2017](https://www.visualstudio.com/vs/community/) or command line.

- VS2017: open Fanray.sln, make sure Fan.Web is the startup project, ctrl + F5
- Command line: do the following
 ```
cd <sln folder>
dotnet restore
cd src/Fan.Web
dotnet run
```

Database is created for you on app initial launch. Below is the default connection string, to adjust it go to `appsettings.json`

```
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=Fanray;Trusted_Connection=True;MultipleActiveResultSets=true"
},
```

You will see the blog setup page on the first launch.

## Create My Blog

On the initial launch you will see the following form, fill it out.

![](img/Create-My-Blog.PNG)