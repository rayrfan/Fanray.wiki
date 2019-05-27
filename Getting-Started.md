- [Prerequisite](#prerequisite)
- [Start Running](#start-running)
- [Create My Blog](#create-my-blog)
- [Admin Settings](#admin-settings)
- [Preferred Domain](#preferred-domain)

## Prerequisite

Fanray v1.1 runs on [.NET Core 2.2](https://www.microsoft.com/net/download) and [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads). Any of the free SQL Server editions, LocalDB, Express, Developer will be sufficient.

## Start Running

Clone the repo then run from either [VS2019](https://www.visualstudio.com/vs/community/) or command line.

- VS2019: open `Fanray.sln`, make sure `Fan.WebApp` is the startup project, Ctrl + F5
- Command line: do the following, then go to http://localhost:5001

 ```text
cd <sln folder>
dotnet restore
cd src/Core/Fan.WebApp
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

## Admin Settings

After you created your blog, go to Settings and enter your Disqus and Google Analytics information.

<img src="img/Admin-Settings.PNG" />

Currently [Disqus](https://disqus.com/) is the only way to do comments, simply copy your **Disqus Shortname** and save it to your [[Admin - Settings]] under Blog settings.

To find your Disqus Shortname, go to disqus.com > Admin > select your site > Settings > General

![Disqus shortname](img/Comments-disqus-shortname.png)

## Preferred Domain

The preferred domain is the one that you would liked used to index your site's pages (sometimes this is referred to as the canonical domain), this Google document [Set your preferred domain (www or non-www)](https://support.google.com/webmasters/answer/44231?hl=en) explains it very well.

Basically you'd have a preference on whether you want your domain to start with **www** or without it. Since this particular requirement is so common, Fanray provides a dead simple option in appsettings.json for you to turn it on or off.

Out of box you'd find the following in `appsettings.Production.json`

```javascript
"AppSettings": {
    // The preferred domain to use: "auto" (default), "www" or "nonwww". https://support.google.com/webmasters/answer/44231?hl=en
    // - "auto" will use whatever the url is given, will not do forward
    // - "www" will forward root domain to www subdomain, e.g. fanray.com -> www.fanray.com
    // - "nonwww" will forward www subdomain to root domain, e.g. www.fanray.com -> fanray.com
    "PreferredDomain": "www",

    ...
}
```