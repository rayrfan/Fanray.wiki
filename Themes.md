Fanray v2.0 comes with only one theme, v2.1 will bring a second one.  In the meantime it's not hard to create your own.

## Folders

Go to `Fan.Web` and take a look at the `Themes` folder you will find the Clarity theme there.  It's a theme I created with Bootstrap4, you can dupliate this folder to build your own theme. But first let's go over what's in it.

Under the Clarity folder there are 3 folders `js`, `scss` and `Views`. The js and scss are your javascript and css code, they will be built and placed in the Fan.Web/wwwroot/Themes/Clarity `js` and `css` folders respectively, see the 2nd picture below.

The `Views` folder is where your site pages are, it's composed of a list of razor views, partial views and view components.  If you've ever developed Asp.net Core web applications these should be very familiar to you.  

## View Models

Generally a theme really has no limits on what frontend framework it uses so long they display the correct data. Each .cshtml renders data from View Models, for blog specific view models it's located in Fan.Blog/ViewModels, for non blog specific ones Fan.Web/ViewModels.  

## Key CSS files

If you look at the picture to the right, you see two css file in the wwwroot folder `styles.css` and `content.css`.  All Fanray themes must provide these 2 css files

- **style.css**: the theme styles for client site.
- **content.css**: the content styles for the editor, it includes **typography** and the **content width** from the theme styles. This css file enables user to see the exact post styling while the user is still composing the post.

<p align="center">
<img src="img/Theme-folder.png" />
<img src="img/Theme-folder-wwwroot.png" />
</p>
