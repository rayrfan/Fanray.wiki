A widget is a piece of UI that displays inside widget areas normally surround the main contents of a website. They are frequently seen on applications such as CMS, Blog and eCommerce. Develop a widget when you want to show a visual element that user can drag and drop between widget areas. Widget areas are either system defined or custom defined by theme designers.

## Concepts

### Widget

BlogCategories is an example of a widget that shows up in a Widget Area.  A widget could have both **data** to display, e.g. `List<Category>` and **settings** on how to display the data, e.g. `ShowPostCount`.

### Widget Area

An area on the site that contains a list of widgets.  The areas are either defined by the system or defined by a theme designer.  The widget areas are specified in the **theme.json** file inside a theme's folder.  When a user activates a theme, the theme-defined widget areas will be registered into the system.

#### System-defined widget areas

The system pre-defines a set of areas for commonly used scenarios, such as sidebars, footers etc.  When themes use these predefined areas, they have the advantage of maintaining the areas' existing widgets when user switches themes.  

#### Theme-defined widget areas

On the other hand it's impossible to foresee all locations on the site that a designer would want to place a widget area, so designers are free to defined their own areas.  When end user switches to a new theme the widgets inside the previous theme's defined areas will be automatically copies to the new theme's first widget area if there is one.

The system-defined areas include the following.  

- **blog-sidebar1** intends to be the primary sidebar when theme has only 1 sidebar
- **blog-sidebar2** intends to be the secondary sidebar when theme supports 2 sidebars
- **blog-before-post** intends to show up before a single blog post
- **blog-after-post** intends to show up after a single blog post
- **blog-before-post-list** intends to show up before a list of blog post, like on the index page
- **blog-after-post-list** intends to show up after a list of blog post, like on the index page
- **footer1** site footer
- **footer2** when site footer has two columns
- **footer3** when site footer has three columns

Note, the area names are purely suggestive as to where they intend to show up on the site, designers are free to place an area anywhere on her theme.

Below is the markup you'd see on a site theme that represents a widget area.  It looks just like any other html, it is in fact a asp.net core tag helper that will render a widget area of the given key.

`<widget-area id="blog-sidebar1" />`

## Develop a widget

A widget is a class that derives from the `Widget` base class.

```c#
/// <summary>
/// Widget base class.
/// </summary>
public class Widget : Extension
{
    /// <summary>
    /// Id of the widget instance.
    /// </summary>
    public int Id { get; set; }
    /// <summary>
    /// The id of the area the widget instance resides in.
    /// </summary>
    public string AreaId { get; set; }
    /// <summary>
    /// Widget title (optional). 
    /// </summary>
    /// <remarks>
    /// The title can be left blank and if so the html will not emit for the title.
    /// </remarks>
    public string Title { get; set; }
}
```

The base class provides common properties shared by all widgets. Widgets are persisted as JSON and saved in the Core_Meta table, the `Id` property is the id of a row in this table. Widgets must live inside a Widget Area, the `AreaId` is the id of that area, it is a string. And all widgets have a title, this is displayed on top of the widget and part of all widget settings. Your derived widget class should have properties specific to your widget.

For example, `BlogTagsWidget` has additional properties it requires for displaying blog tags. Notice the data annotation attribute is used for validation of its property when user updates the widget's settings.

```c#
public class BlogTagsWidget : Widget
{
    public BlogTagsWidget()
    {
        Title = "Tags";
    }

    /// <summary>
    /// Maximum number of tags displayed. Default 100, range must be between 1 and 10,000.
    /// </summary>
    [Range(1, 10000, ErrorMessage = "Value for {0} must be between {1} and {2}.")]
    public int MaxTagsDisplayed { get; set; } = 100;

    /// <summary>
    /// Whether to show post count.
    /// </summary>
    public bool ShowPostCount { get; set; } = true;
}
```

