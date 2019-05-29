Every application in Fanray has settings, for example the `Fan` project which is considered the core application has `CoreSettings`, the `Fan.Blog` app has `BlogSettings`. These settings classes are a POCO class that implements `ISettings` interface. For example, here is CoreSettings.cs

```c#
public class CoreSettings : ISettings
{
    /// <summary>
    /// Title of the blog. Default "Fanray".
    /// </summary>
    public string Title { get; set; } = "Fanray";

    /// <summary>
    /// Short description on what the blog is about. Default "A fanray blog".
    /// </summary>
    public string Tagline { get; set; } = "A fanray blog";

    /// <summary>
    /// Default theme "Clarity".
    /// </summary>
    public string Theme { get; set; } = "Clarity";

    /// <summary>
    /// Gets or sets the timezone id for the site. Default "UTC".
    /// </summary>
    public string TimeZoneId { get; set; } = "UTC";

    /// <summary>
    /// The Google Analytics Tracking ID.
    /// </summary>
    public string GoogleAnalyticsTrackingID { get; set; }

    /// <summary>
    /// Has the setup happened, true will let system skip setup, false will forward to setup page.
    /// </summary>
    public bool SetupDone { get; set; } = false;
}
```

Fanray serializes these settings into the `Core_Meta` table.

![](img/Core_Meta-Table.png)

The settings are retrieved and saved through `ISettingService`. The `SettingsService` flattens settings class names and property names, lowercase them and concatenate them with a period. Because settings are so essential to the system, they are cached upon retrival.

```c#
namespace Fan.Settings
{
    /// <summary>
    /// The settings service contract.
    /// </summary>
    public interface ISettingService
    {
        Task<T> UpsertSettingsAsync<T>(T settings) where T : class, ISettings, new();
        Task<T> GetSettingsAsync<T>() where T : class, ISettings, new();
        Task<bool> SettingsExist();
    }
}
```