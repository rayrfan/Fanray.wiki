# Setting up Fanray

- [Prerequisite](#prerequisite)
- [Start Running](#start-running)
- [Create My Blog](#create-my-blog)
- [Disqus](#disqus)

## Prerequisite

Fanray v1.1 runs on [.NET Core 2.2](https://www.microsoft.com/net/download) and [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads). Any of the free SQL Server editions, LocalDB, Express, Developer will be sufficient.

## Start Running

Clone the repo then run from either [VS2017](https://www.visualstudio.com/vs/community/) or command line.

- VS2017: open `Fanray.sln`, make sure `Fan.Web` is the startup project, ctrl + F5
- Command line: do the following, then go to http://localhost:5001

 ```text
cd <sln folder>
dotnet restore
cd src/Fan.Web
dotnet run
```

Database is created for you on app initial launch. Below is the default connection string, to adjust it go to `appsettings.json`

```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\MSSQLLocalDB;Database=Fanray;Trusted_Connection=True;MultipleActiveResultSets=true"
},
```

## Create My Blog

Upon initial launch of the app, you will see the following form asking for some basic site info as well as info to create an administrator user.

![Blog setup](img/Fanray-blog-setup.png)

## Disqus

Currently [Disqus](https://disqus.com/) is the only way to do comments, simply copy your **Disqus Shortname** and save it to your [[Admin - Settings]] under Blog settings.

To find your Disqus Shortname, go to disqus.com > Admin > select your site > Settings > General

![Disqus shortname](img/Comments-disqus-shortname.png)
