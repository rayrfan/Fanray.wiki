Fanray v2.0 has the basic theme infrastructure implemented but it only comes with one theme, v2.1 will bring a second one.  In the meantime it's not hard to create your own.

Go to Fan.Web and take a look at the `Themes` folder you will find the Clarity theme there.  It's a theme I created with Bootstrap4, you dupliate this folder to build your own theme. But first let's go over what's in it.

Under the Clarity folder there are 3 folders `js`, `scss` and `Views`. The js and scss are your javascript and css code, they will be built and placed in the Fan.Web/wwwroot/Themes/Clarity `js` and `css` folders respectively, see the 2nd picture below.

The `Views` folder is where your site pages are, it's composed of a list of razor views, partial views and view components.  If you've ever developed Asp.net Core web applications these should be very familiar to you.  

The key is to go through each .cshtml and see what data they try to render.  All data displayed come from View Models, check them out.  Your theme really has no limits other than displaying these data, it can use whatever frontend framework you please.

![](img/Theme.png)
![](img/Theme-wwwroot.png)
