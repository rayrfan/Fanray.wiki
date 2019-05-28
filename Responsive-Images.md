Fanray uses [Responsive Images](https://developer.mozilla.org/en-US/docs/Learn/HTML/Multimedia_and_embedding/Responsive_images) to serve the best image to the client based on the client's viewport size and screen density, thus saves bandwidth and boosts client response time. Responsive Images is part of responsive web design, it's done through the img tag's `srcset` and `sizes` attributes.

When you upload an image to Fanray, it resizes your image to different sizes, see [[Image Resizing]]. Suppose you uploaded a landscape image _autum.jpg_ that is over 1600px on its width, Fanray will resize it into the following sizes 400px, 800px, 1200px and 1600px. Then Fanray will output the following code to serve a particular version of your image based on client's viewport size and screen density.

```html
<img src="img/autum-800.jpg"
     srcset="img/autum-400.jpg 400w,
             img/autum-800.jpg 800w,
             img/autum-1200.jpg 2x,
             img/autum-1600.jpg 3x"
     sizes="(max-width: 800px) 100vw, 1200px"
     alt="autum">
```

The above img tag renders an 800px image by default, but depending on the client's viewport size and screen density, it actually may serve the 400px, 800px, 1200px or 1600px version of the image.

The `sizes="(max-width: 800px) 100vw, 1200px"` attribute says if client viewport size is <= 800px then let the viewport decide 100%, otherwise use 1200px.  In other words, it is basically saying when _client screen density is 1x_, and when client's viewport size is <= 400px, use the 400px image; if viewport size is <= 800px, use the 800px image; in all other cases use 1200px image. It is equivalent to `sizes="(max-width: 400px) 400px, (max-width: 800px) 800px, 1200px"`.

However, regardless of client's viewport size, when client density is between 1x and 2x, i.e. > 1x && <=2x, the 1200px image will be served; when it is greater than 2x, the 1600px image is served.

To see this happen in action, I prepared [a separate repo](https://github.com/FanrayMedia/responsive-images) for demoing purpose.
