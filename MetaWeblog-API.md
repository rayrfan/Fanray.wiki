[MetaWeblog API](https://en.wikipedia.org/wiki/MetaWeblog) enables you to use clients other than the browser to interact with your blog, such as [Open Live Writer](http://openlivewriter.org/). To make this happen you need to have a few things in place.

- __API__: See `IMetaWeblogService` and `MetaWeblogService`.
- __RSD__: [Really Simple Discoverability](https://en.wikipedia.org/wiki/Really_Simple_Discovery) is an XML document that describes the MetaWeblog API endpoint, see `Rsd.cshtml` in Clarity theme's Views blog folder. You can find this link in the blog layout's head section `<link rel="EditURI" type="application/rsd+xml" title="RSD" href="~/rsd" />`.
- __Wlwmanifest.xml__: An XML document that configures Open Live Writer. You can find it in `Fan.WebApp > wwwroot` folder. You can find a link point to this doc in the blog layout's head section `<link rel="wlwmanifest" type="application/wlwmanifest+xml" href="~/wlwmanifest.xml" />`.
