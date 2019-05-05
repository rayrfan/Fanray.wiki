# Fanray Architecture

Fanray has an _extensible_ and _multitiered_ architecture.

- [Extensible](#Extensible)
  - [Extensions](#Extensions)
  - [Solution Structure](#solution-structure)
  - [Limitation](#Limitation)
- [Multitiered](#Multitiered)
  - [Client](#Client)
  - [Web](#Web)
    - [Clarity Theme](#clarity-theme)
    - [Admin Panel](#admin-panel)
  - [Domain](#Domain)
  - [Data](#Data)
  - [Storage](#Storage)

## Extensible

> [Extensible design](https://en.wikipedia.org/wiki/Extensibility#Extensible_design) in software engineering is to accept that not everything can be designed in advance. A light software framework which allows for changes is provided instead. - _Wikipedia_

### Extensions

Fanray provides an extension mechanism for you to bring in additional features and designs by building _plugins_, _themes_ and _widgets_. In addition Fanray is a starter kit that provides essential services and structure for you to build your own _application_.

![](img/Architecture-Extensible-Design.png)

- **Widgets**: A widget is a piece of UI that displays inside widget areas. Develop a widget when you want to show a visual element that user can drag and drop between widget areas. Widget areas are either system defined or defined by theme designers.
- **Plugins**: A plugin adds a feature and it may or may not have any UI element. Develop a plugin when the feature is optional to the core app. Plugins help the core stay focused on essential functionality and not to become bloated.
- **Themes**: A theme is the website visitors see, it has a set of pages deisngers have full control over. It may contain 0 or more widget areas to display widgets, and plugin areas for injecting plugin UI elements.
- **Applications**: An application is a major functionality people can use, like a blog, forum or ecomerce etc.

### Solution Structure

| Folders | Description |
| --- | --- |
| sln | solution files such as .gitignore
| sql | .sql upgrade files
| src | source code
| &nbsp;&nbsp; Core | Core projects
| &nbsp;&nbsp;&nbsp;&nbsp; Fan | core class library
| &nbsp;&nbsp;&nbsp;&nbsp; Fan.Blog | blog application
| &nbsp;&nbsp;&nbsp;&nbsp; Fan. Web | web infrastructure
| &nbsp;&nbsp;&nbsp;&nbsp; Fan.WebApp | web application
| &nbsp;&nbsp; Plugins | Plugin projects, Shortcodes etc.
| &nbsp;&nbsp; Themes |  Theme projects, Clarity etc.
| &nbsp;&nbsp; Widgets | Widget projects, SocialIcons etc.
| test | test projects

Each extension project contains all necessary files within itself, .cs, .cshtml, .css, .js, .json, images etc. The manifest files are copied over to Fan.WebApp at build time automatically by MSBuild. The client artifacts are prepared and copied to Fan.WebApp's wwwroot by running package.json scripts manually.

Fan.Blog, the blog application, lives inside Core project folder. I didn't make application as an extension like widgets, plugins or themes because I want its view files to live with the themes instead of with the application for it's much easier for the designers to work on the themes. The exception are the views inside widgets as they are optional to a theme. If the designer does include widget areas on her theme, then she needs to visit the views of each widget to design the css accordingly.

### Limitation

Ideally the WebApp project should not have any dependencies on widgets, plugins and themes projects. Once these extensions are developed, they should be able to deploy to the main web app by just dropping in their DLL and manifest files at run time. However this requires hot loading and unloading of DLLs, that feature is coming in .NET Core 3.0. Currently, Fan.WebApp still requires project dependencies on these extension projects to get their DLLs.

## Multitiered

Fanray also follows [multitier architecture](https://en.wikipedia.org/wiki/Multitier_architecture), the diagram below shows the basic flow among its different tiers. Defining clear responsibilities of each tier and obeying to them are important.

![](img/Fanray-Architecture.PNG)
TODO

### Client

Right now you can interact with Fanray in a browser or with a client that supports MetaWeblog API such as [Open Live Writer](http://openlivewriter.org/). The web client can be either a traditional multi-page app or a SPA. The responsibilites of the client UI is to display data, collect data, perform client side validation and post data back to server.

### Web

The Web Tier provides a theme which is the public facing site and an Admin Panel for admins to manage and author posts.

#### Clarity Theme

The default Clarity theme is a typical multi-page ASP.NET Core MVC app. For MVC applictions I follow the __Skinny Controllers, Fact Models and Dumb Views__ principle.

This allows the Controllers to stay really simple and only take on its primary responsibility of directing traffic. It contains no business or data access logics other than calling service to get some data, convert it to a view model and direct a view to display the view model.

This also allows the Views to focus on only displaying data and perfoming presnetational logic. It thus gives the Designers very clean view pages to do web design and styling.

#### Admin Panel

The Admin Panel leverages the flexibility of Vue.js, the elegance of Vuetify.js, and the power of ASP.NET Core Razor Pages to provide a __mini-SPAs design__ that is easy to use for the end users as well as extensible as a foundation that supports extensions like plugins and widgets. I call it mini-SPAs because it consists of multiple Razor pages where each page contains an Vue.js application. When developing plugins for example, you often need a settings page to configure the plugin and this page needs to be part of the Admin Panel and accessile only to admins. This design gives you the flexibility to have the settings page live inside your plugin project yet it is part of the Admin Panel at run time.

### Domain

The Domain Tier, a.k.a. BLL, contains a set of services and models. This tier does the heavy lifting, it handles business rules, validation, caching, calling repositories for data etc. Having these logics in the middle tier instead of inside the controllers has the advantage of not having duplicate logic for different client types. It also keeps the Data Tier very focused on data access logic.

### Data

The data tier or DAL uses EF Core and SQL Server as its default ORM and database.  Since the data tier is built with Repository Pattern, you can swap in your own ORM and database of choice.

TODO
To achieve the flexibility of building an application as 

### Storage

TODO