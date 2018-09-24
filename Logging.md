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

A request is common thing to search through the log, ASP.NET Core outputs detailed debug information during development. See the next section on Seq.

## Seq

Seq is recommended logging during development of Fanray. 

### Install

To use Seq first download and install it from https://getseq.net/ 

### Config and Use

The configuration for Seq is in `appsettings.json`, to use it during development go to http://localhost:5341

```bash
{
    "Name": "Seq",
    "Args": {
        "serverUrl": "http://localhost:5341"
    }
}
```

### Example

As an example, when I publish a new post from Open Live Writer, Seq records the following.  It shows a round trip of request with id "**0HLH1ICD1KGGF:00000001**", the bottom rectangle shows the start of the request while the top rectangle marks the finish of it.

<img src="img/Logging-seq.png" />

## Application Insights

TODO

## File

Logging to file on Azure can be found in the following place after you open Kudu from the Azure Portal, `d:\home\site\wwwroot\logs`

<img src="img/Logging-file-Azure.png" />
