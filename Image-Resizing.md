Image resizing is a common requirement but .NET Core currently does not have System.Drawing or something equivalent, so we have to rely on third party libraries.

There are many libraries do the job, I've chosen [ImageSharp](https://github.com/SixLabors/ImageSharp) on the combination of the following factors: speed, library size, output file size and output file quality. I've created a separate repo [DotNetCoreImageResizing](https://github.com/FanrayMedia/DotNetCoreImageResizing) to compare it with Magick.NET, another choice I was using prior to ImageSharp.

![](img/Image-Resizing.png)