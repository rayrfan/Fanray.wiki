## Tests as Specs

> Tip: To better understand the code, first get an overview on the design, then go over the tests as they describe how the system should behave.

Test names are written in a fashion as if they were business specs. For example, `User_can_drag_a_widget_from_an_area_to_another_area` is a test case for the `WidgetService` class, the test name is a sentence with its words connected by unserscores that explains a business rule. For the test implementations, the Given, When, Then pattern is used which is similar to the Arrange, Act, Assert pattern. For this test, in the _Given_ stage it sets up any test data needed by the test in the in-memory database. The _When_ stage perform the action indicated by the test name, followed by the _Then_ stage to verify assertions.

```c#
[Fact]
public async void User_can_drag_a_widget_from_an_area_to_another_area()
{
    // Given a widget in area blog sidebar1
    var widgetId = await _svc.CreateWidgetAsync(MY_WIDGET_FOLDER);
    await _svc.AddWidgetToAreaAsync(widgetId, WidgetService.BlogSidebar1.Id, 0);

    // When user drags the widget from area sidebar1 to area sidebar2
    await _svc.RemoveWidgetFromAreaAsync(widgetId, WidgetService.BlogSidebar1.Id);
    await _svc.AddWidgetToAreaAsync(widgetId, WidgetService.BlogSidebar2.Id, 0);

    // Then area sidebar1 would not have the widget anymore
    var area1 = await _svc.GetAreaAsync(WidgetService.BlogSidebar1.Id);
    Assert.DoesNotContain(widgetId, area1.WidgetIds);

    // and area sidebar2 would have the widget
    var area2 = await _svc.GetAreaAsync(WidgetService.BlogSidebar2.Id);
    Assert.Contains(widgetId, area2.WidgetIds);

    // and widget's areaId will be updated too
    var widgetAgain = await _svc.GetExtensionAsync(widgetId);
    Assert.Equal(WidgetService.BlogSidebar2.Id, widgetAgain.AreaId);
}
```

## In-Memory Databases

Fanray has both Unit and Integration tests. Traditionally speaking, Unit Tests are free from dependencies like databases or configuration files, all those are mocked; whereas Integration Tests need to involve more tiers and are usually dependent on other data sources. However, with ASP.NET Core and EF Core there are _in memory_ databases available to use when it comes to testing. Thus, the lines between unit tests and integration tests are somewhat blurred.

Take a look at the `IntegrationTestBase` class, it provides two available in-memory databases, the _SQLite Database Provider in-memory mode_ and the _Entity Framework Core In-Memory Database_. The difference I found is that former is able to maintain the Integrity Constraint better than the latter, hence I'm using SQLite in-mem mode for my integration tests.

```c#
/// <summary>
/// Returns <see cref="CoreDbContext"/> with SQLite Database Provider in-memory mode.
/// </summary>
private FanDbContext GetContextWithSqlite()
{
    var connection = new SqliteConnection() { ConnectionString = "Data Source=:memory:" };
    connection.Open();

    var builder = new DbContextOptionsBuilder<FanDbContext>();
    builder.UseSqlite(connection);

    var context = new FanDbContext(builder.Options, _loggerFactory);
    context.Database.EnsureCreated();

    return context;
}

/// <summary>
/// Returns <see cref="CoreDbContext"/> with Entity Framework Core In-Memory Database.
/// </summary>
private FanDbContext GetContextWithEFCore()
{
    var _options = new DbContextOptionsBuilder<FanDbContext>().UseInMemoryDatabase("FanInMemDb").Options;
    return new FanDbContext(_options, _loggerFactory);
}
```

## Run Test In Parallel

When running tests in Visual Studio, remember to turn on __Run Test In Parallel__ a switch on top of the Test Explorer.  This will run all the tests in parallel, xUnit has its way of specifing which tests are bundled to run together and you can google on that topic and take a further look. But basically this is not just for performance reason by also it ensures your code stability, as I have encoutnered issues that only show up when you run tests together in parallel.