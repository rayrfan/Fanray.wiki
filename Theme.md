- [Overview](#overview)
- [Theme Project](#theme-project)
- [Theme Manifest File](#theme-manifest-file)
- [Widget Areas](#widget-areas)
- [Views](#views)
- [Client](#client)

## Overview

Designers can fully customize Fanray's public facing site through a theme. A theme consists of __client artifacts__ i.e. CSS, images, JavaScript etc., a set of __Razor Views__ and a __manifest file__. Let's take a look at the default _Clarity_ theme.

![](img/Theme-Project.png)

## Theme Project

A theme project is really just a Razor Class Library. Create a theme under `scr\Themes` folder with these steps.

- Inside Visual Studio, go to File menu, select New > Project.
- Select __ASP.NET Core Web Application__.
- Input project name, for example "Clarity" > OK.
- Verify ASP.NET Core 2.2 or later is selected.
- Select __Razor Class Library__ > OK.

Open the .csproj file, make sure the __Sdk__ is `Microsoft.NET.Sdk.Razor` and __TargetFramework__ is `netcoreapp2.2`, update them if they are different.

Then copy the following and paste it before the closing `Project` tag. This will copy necessary artifacts from the plugin project into the `Fan.WebApp` project at build time.

```xml
  <ItemGroup>
    <Content Include="theme.json" CopyToOutputDirectory="PreserveNewest" />
  </ItemGroup>

  <Target Name="CopyArtifacts" AfterTargets="Build">
    <PropertyGroup>
      <CopyToDir>..\..\Core\Fan.WebApp\Themes\Clarity</CopyToDir>
    </PropertyGroup>

    <ItemGroup>
      <ManifestToCopy Include="$(OutputPath)\theme.json" />
    </ItemGroup>

    <RemoveDir Directories="$(CopyToDir)" />
    <MakeDir Directories="$(CopyToDir)" Condition="!Exists('$(CopyToDir)')" />
    <Copy SourceFiles="@(ManifestToCopy)" DestinationFiles="$(CopyToDir)\%(RecursiveDir)%(FileName)%(Extension)" />
  </Target>
```

## Theme Manifest File

Each theme requires a manifest file called `theme.json` to be at the root of the theme project. The system loads the theme based on this file, here is the default theme Clarity's manifest file.

```json
{
  "name": "Clarity",
  "description": "A Bootstrap 4 based theme for Fanray blog.",
  "version": "1.1.0",
  "themeUrl": "https://www.fanray.com",
  "author": "Ray Fan",
  "authorUrl": "https://www.fanray.com",
  "license": "Apache 2.0",
  "licenseUrl": "https://www.apache.org/licenses/LICENSE-2.0",
  "tags": [ "responsive", "right-sidebar" ],
  "widgetAreas": [
    {
      "id": "blog-sidebar1",
      "name": "Blog Sidebar"
    },
    {
      "id": "blog-after-post",
      "name": "Blog After Post Content"
    }
  ]
}
```

Most of the propeties are self-explanatory and they represent plugin information to be displayed inside the Admin Panel. But the `widgetAreas` requires some explanations.

## Widget Areas

Go find and open `Clarity > Views > Shared > _Layout.cshtml`, you will see `<widget-area id="blog-sidebar1" />`. This is an widget area with the id registered in the `theme.json` above. Widget areas are optional, meaning designers can choose not to use any of them, but when used they will display a list of widgets.

The Clarity theme uses two widget areas, `blog-sidebar1` and `blog-after-post` intended display widgets on a sidebar and after a blog post. I say "intended" because the area names are purely suggestive and each widget area renders a `div` html, the deisnger can really choose to use or place them anywhere on her theme.

There are two kinds of widget areas, __System Defined__ and __Theme Defined__. Clarity is using two Sytem Defined widget areas, for more info on these see [Widgets page](https://github.com/FanrayMedia/Fanray/wiki/Widget#system-defined-widget-areas). Basically, using System Defined areas has the advantage of maintaining existing widgets when user switches to a different theme. The System Defined areas try to cover common scenarios, but designers have the freedom to create whatever widget areas they want and place these anywhere they want.  

To do this just add your area to the `widgetAreas` array by giving an `id` and `name` like this,

```json
    {
      "id": "my-area",
      "name": "My area."
    }
```

Then you can place it anywhere you want on the theme views, like this `<widget-area id="my-area" />`. Once the site is launched the system will register your new area.

But be aware 1. once your widget area is registered with the system with the id you give, any update to the id will yield a new area; 2. if the user switches to a different theme, the Theme Defined widgets will not be carried over to the new theme.

## Views

A theme has a list Razor Views, below is a break down of these files inside the `Clarity > Views` folder.

| Files | Description |
| --- | --- |
| Blog |
| &nbsp;&nbsp; _PostInfo | post info, date, info, tags etc.
| &nbsp;&nbsp; Archive | posts for a particular year, month
| &nbsp;&nbsp; Category | posts for a category
| &nbsp;&nbsp; Index | blog main page
| &nbsp;&nbsp; Post | a single post
| &nbsp;&nbsp; Rsd | used by MetaWeblog API
| &nbsp;&nbsp; Tag | posts for a tag
| Shared |
| &nbsp;&nbsp; _Layout | the layout
| &nbsp;&nbsp; 404 | page not found
| &nbsp;&nbsp; Analytics | google analytics*
| &nbsp;&nbsp; CookieConsent | cookie consent alert*
| &nbsp;&nbsp; Error | error page other than 404 
| &nbsp;&nbsp; Footer | footer*
| &nbsp;&nbsp; Header | header*

The (*) are ViewComponents.

The Blog views have to be named as they are, except the partial view _PostInfo, these are part of MVC, see `BlogController` for their respective action methods.

Since views are just really to present data, designers have the freedom to change the content of these views as they wish, so long the _View Models_ passed in by the controller's action methods are the same. You can find these view models in `Fan.Web/Models` folder.  

## Client

Desingers have the freedom to use whatever font-end libraries and technologies they like. For Clarity, I'm using npm, SCSS, Bootstrap 4 etc. All client artifacts are packaged into the `dist` folder and them copied to `Fan.WebApp > wwwroot > themes` at build time.

There are two CSS files need attention `styles.css` and `content.css`.  All Fanray themes must provide these 2 css files,

- **style.css**: the theme styles for client site.
- **content.css**: the content styles for the editor, it includes **typography** and the **content width** from the theme styles. This css file enables user to see the exact post styling while the user is still composing the post.