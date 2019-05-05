# Preferred Domain

The preferred domain is the one that you would liked used to index your site's pages (sometimes this is referred to as the canonical domain), this Google document [Set your preferred domain (www or non-www)](https://support.google.com/webmasters/answer/44231?hl=en) explains it very well.

Basically you'd have a preference on whether you want your domain to start with **www** or without it. Since this particular requirement is so common, Fanray provides a dead simple option in appsettings.json for you to turn it on or off.

Out of box you'd find the following in `appsettings.Production.json`

```javascript
"AppSettings": {
    // The preferred domain to use: "auto" (default), "www" or "nonwww". https://support.google.com/webmasters/answer/44231?hl=en
    // - "auto" will use whatever the url is given, will not do forward
    // - "www" will forward root domain to www subdomain, e.g. fanray.com -> www.fanray.com
    // - "nonwww" will forward www subdomain to root domain, e.g. www.fanray.com -> fanray.com
    "PreferredDomain": "www",

    ...
}
```
