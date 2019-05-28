When you upload an image to the blog, your image gets resized and saved as shown in the following diagram.

![](img/Image-Resizing.png)

## Sizes

The number of copies and their sizes are application specific. For example for the blog app, based on your upload image dimension, it may save up to 5 different copies including the original. You can find the specifies in blog app's `ImageService` class.

- **Small**: 400px
- **Medium**: 800px
- **Medium Large**: 1200px
- **Large**: 1600px
- **Original**

Suppose say you upload a landscape image with its width over 1600px, you will have end up having all 5 copies saved. The height of the image will be adjusted in proportion to the width.

## Storage

You can configure Fanray to save the uploaded files to either file system or Azure Blog Storage. If you want to have all files of your website under one folder, maybe because you want to potentially zip up and backup easier, then use file system. If you run your website on Azure, I recommend the Blob Storage.

## ImageSharp

Image resizing is a common requirement but .NET Core currently does not have System.Drawing or something equivalent, so we have to rely on third party libraries.

There are many libraries do the job, I've chosen [ImageSharp](https://github.com/SixLabors/ImageSharp) on the combination of the following factors: speed, library size, output file size and output file quality. I've created a [separate repo](https://github.com/FanrayMedia/DotNetCoreImageResizing) to compare it with Magick.NET, another choice I was using prior to ImageSharp.

## Strategies

I want to briefly mention another approach I've looked at when it comes to image resizing. The approach is to resize through the image URL by attaching parameters needed to the URL. For example,

- `https://mysite.com/images/200/100/my-pic.jpg`
- `https://mysite.com/images/my-pic.jpg?w=200`

The resizing doesn’t happen till a request is made to the URL. There are pros and cons with each approach, it all depends on your situation.

With this approach, you only resize when you need to and you can defer a lot of the resizing to a background job to handle. But on the other hand you may need to have extra logic in place for caching and preventing DOS attacks. For instance someone could potentially play around with the image URL parameters to generate more image copies. Andrew Lock has a [nice post](https://andrewlock.net/using-imagesharp-to-resize-images-in-asp-net-core-part-3-caching) on this topic.
