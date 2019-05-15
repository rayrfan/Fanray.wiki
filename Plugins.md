# Description

A plugin adds a feature that can be turned on or off by activating or deactivating the plugin, it may or may not have any UI element. Develop a plugin when the feature is optional to the core app. Plugins help the core stay focused on essential functionality and not to become bloated.

![](img/Plugins.png)

## Develop a plugin

A plugin is a class that derives from the `Plugin` base class.

```c#
    /// <summary>
    /// Plugin base class.
    /// </summary>
    public class Plugin : Extension
    {
        /// <summary>
        /// Plugin meta id.
        /// </summary>
        [JsonIgnore]
        public int Id { get; set; }

        /// <summary>
        /// Returns true if plugin is active.
        /// </summary>
        public bool Active { get; set; }

        /// <summary>
        /// Return plugin's foot content view name, default is null.
        /// </summary>
        /// <returns></returns>
        public virtual string GetFootContentViewName() => null;

        /// <summary>
        /// Returns plugin's foot script view name, default is null.
        /// </summary>
        /// <returns></returns>
        public virtual string GetFootScriptsViewName() => null;

        /// <summary>
        /// Returns plugin's styles view name, default is null.
        /// </summary>
        /// <returns></returns>
        public virtual string GetStylesViewName() => null;

        /// <summary>
        /// Plugin's Configure startup method.
        /// </summary>
        /// <param name="app"></param>
        /// <param name="env"></param>
        public virtual void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
        }

        /// <summary>
        /// Plugin's ConfigureService startup method.
        /// </summary>
        /// <param name="services"></param>
        public virtual void ConfigureServices(IServiceCollection services)
        {
        }
    }
```

The base provides basic properties `Id` and `Active`. Since plugins are persisted as JSONs in the Core_Meta table, `Id` property is the id of a row in this table. Plugins can be either active or inactive, `Active` property represents this state.

The base also provides methods you can override.  These methods are there for either initialization purpose or for injecting UI, js or css elements into the view.

The `Configure` and `ConfigureServices` methods are used if your plugin depends on other servies that you need to add during startup as well as wiring up any events to event handlers. The `ShortcodesPlugin` is a good example which adds the `ShortcodeService` and wiring up `ModelPreRender<T>` events to process the post content before it displays to users.

The `GetFootContentViewName`, `GetFootScriptsViewName` and `GetStylesViewName` methods are used to inject html elments, js scripts and css styles into the theme view layout.

The actual UI elements are Razor views (.cshtml) that live inside plugin's `Components` folder with a simple ViewComponent class that returns the view.

Your plugin class itself also contains any settings your plugin would need as class properties. A good example is the `ForkMeRibbonPlugin` which lets user set the position and text of the ribbon.