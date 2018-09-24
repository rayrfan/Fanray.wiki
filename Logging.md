Fanray uses Structured Logging and logs to the following sources

- Console
- Text file
- Seq
- Application Insights

The logging level and output sources can be configured in `appsettings.json`.  By default in **Development** it logs to Console, Seq and Application Insights and in **Production** Text file and Application Insights.

## Structured Logging

Structured Logging enables you to dump entire objects as JSON into the logs and later search for them with their properties.

```c#
_logger.LogDebug("Show {@BlogPost}", blogPost);
```

A request is common thing to search through the log, ASP.NET Core outputs detailed debug information during development. See the section on Seq.