Fanray is a blog and web app starter kit for .NET Core. Its extensible design allows you to create _plugins_, _themes_ and _widgets_. It provides basic infrastructure for building your own _application_.

![](img/Architecture-Extensible-Design.png)

> [Extensible design](https://en.wikipedia.org/wiki/Extensibility#Extensible_design) in software engineering is to accept that not everything can be designed in advance. A light software framework which allows for changes is provided instead. - _Wikipedia_

- **Widgets**: A widget is a piece of UI that displays inside widget areas. Develop a widget when you want to show a visual element that user can drag and drop between widget areas. Widget areas are either system defined or custom defined by theme designers.
- **Plugins**: A plugin adds a feature that can be turned on or off by activating or deactivating the plugin, it may or may not have any UI element. Develop a plugin when the feature is optional to the core app. Plugins help the core stay focused on essential functionality and not to become bloated.
- **Themes**: A theme is the website visitors see, it has a set of pages deisngers have full control over. It may contain 0 or more widget areas to display widgets, and plugin areas for injecting plugin UI elements.
- **Applications**: An application is a major functionality people can use, like a blog, forum or ecomerce etc.
