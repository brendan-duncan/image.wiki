**image** is a Dart library providing the ability to load, save and manipulate images in a variety of different file formats.

The image library has no dependencies on dart:io or dart:html, so you can use the library for both server and web applications.

**Supported Image Formats:**

_Read/Write:_
* PNG / Animated APNG
* JPEG
* Targa
* GIF / Animated GIF

_Read Only:_
* WebP / Animated WebP
* TIFF
* Photoshop PSD
* OpenEXR

## [API](http://www.dartdocs.org/documentation/image/latest/index.html)

## [Examples](https://github.com/brendan-duncan/image/wiki/Examples)

## [Filter Test](http://brendan-duncan.github.io/filterlab/filter_lab.html)

## Format Decoding Functions

**The following functions provide a high level interface for decoding images. You can also use the format specific Decoder classes to access format-specific data.**

*Generic Decoding Function*
- [Image](http://brendan-duncan.github.io/#image/image.Image) **decodeImage**(List&lt;int&gt; bytes);<br>
  _Decode an image, determining the format of the file by analyzing the bytes.  If the file is an animated image, the first frame is decoded. **Note:** because this function has to determine the format of the image before it can decode it, it is preferable to use a format specific decoding function, such as decodeJpg, if you know what the format is._<br>
  - **bytes**: The contents of the image file.<br>
  Returns: the decoded Image.

- [Animation](http://brendan-duncan.github.io/#image/image.Animation) **decodeAnimation**(List&lt;int&gt; bytes);<br>
  _Decode a potentially animated image, determining the format of the file by analyzing the bytes. If the image isn't animated (a JPEG image, a non-animated GIF, etc), the returned Animation will contain a single frame containing the decoded image._<br>
  - **bytes**: The contents of the image file.<br>
  Returns: the decoded Animation.

- [Image](http://brendan-duncan.github.io/#image/image.Image) **decodeNamedImage**(List&lt;int&gt; bytes, String name);<br>
  _Identify the format of the image using the file extension provided by [name], and decode it with the appropriate decoder. For example, decodeNamedImage(imageData, 'image.jpg') will decode the image as a Jpeg._<br>
  - **bytes**: The contents of the image file.<br>
  - **name**: The name of the file (used to identify format from the file extension).
  Returns the decoded Image.

- [Decoder](http://brenda-duncan.github.io/#image/image.Decoder) findDecoderForData(List<int> bytes);
<br>
  _Returns the Decoder that can decode the given image data._<br>
  - **bytes**: The contents of the image file.<br>

<br>

*Format-Specific Decoding Functions*
- [Image](http://brendan-duncan.github.io/#image/image.Image) **decodeJpg**(List&lt;int&gt; bytes);<br>
  _Decode a JPEG formatted image._<br>
  - **bytes**: The contents of the JPEG file.<br>
  Returns: the decoded Image.

- [Image](http://brendan-duncan.github.io/#image/image.Image) **decodePng**(List&lt;int&gt; bytes);<br>
  _Decode a PNG formatted image. If the PNG is animated, the first frame is decoded._<br>
  - **bytes**: The contents of the PNG file.<br>
  Returns: the decoded Image.

- [Animation](http://brendan-duncan.github.io/#image/image.Animation) **decodePngAnimation**(List&lt;int&gt; bytes);<br>
  _Decode a PNG formatted animation. If the PNG isn't animated, the animation will contain a single frame with the PNG's image._<br>
  - **bytes**: The contents of the PNG file.<br>
  Returns: the decoded Animation.

- [Image](http://brendan-duncan.github.io/#image/image.Image) **decodeGif**(List&lt;int&gt; bytes);<br>
  _Decode a GIF formatted image. If the GIF is animated, the first frame is returned._<br>
  - **bytes**: The contents of the GIF file.<br>
  Returns: the decoded Image.

- [Animation](http://brendan-duncan.github.io/#image/image.Animation) **decodeGifAnimation**(List&lt;int&gt; bytes);<br>
  _Decode an animated GIF file.  If the GIF isn't animated, the animation will contain a single frame with the GIF's image._<br>
  - **bytes**: The contents of the GIF file.<br>
  Returns: the decoded Animation.

- [Image](http://brendan-duncan.github.io/#image/image.Image) **decodePsd**(List&lt;int&gt; bytes);<br>
  _Decode a Photoshop PSD formatted image._<br>
  - **bytes**: The contents of the PSD file.<br>
  Returns: the decoded Image.

- [Image](http://brendan-duncan.github.io/#image/image.Image) **decodeTga**(List&lt;int&gt; bytes);<br>
  _Decode a Targa formatted image._<br>
  - **bytes**: The contents of the TGA file.<br>
  Returns: the decoded Image.

- [Image](http://brendan-duncan.github.io/#image/image.Image) **decodeWebP**(List&lt;int&gt; bytes);<br>
  _Decode a WebP formatted image.  If the WebP is animated ,the first frame is decoded._<br>
  - **bytes**: The contents of the WebP file.<br>
  Returns: the decoded Image.

- [Animation](http://brendan-duncan.github.io/#image/image.Animation) **decodeWebPAnimation**(List&lt;int&gt; bytes);<br>
  _Decode an animated WebP file. If the WebP isn't animated, the animation will contain a single frame with the WebP image._<br>
  - **bytes**: The contents of the WebP file.<br>
  Returns: the decoded Animation.

- [Image](http://brendan-duncan.github.io/#image/image.Image) **decodeExr**(List&lt;int&gt; bytes, {double exposure = 1.0});<br>
  _Decode an OpenEXR formatted image, tone-mapped using the given exposure to a low dynamic range image._<br>
  - **bytes**: The contents of the EXR file.<br>
  Returns: the decoded Image.

- [Image](http://brendan-duncan.github.io/#image/image.Image) **decodeTiff**(List&lt;int&gt; bytes);<br>
  _Decode a TIFF formatted image._<br>
  - **bytes**: The contents of the TIFF file.<br>
  Returns: the decoded Image.

- [Animation](http://brendan-duncan.github.io/#image/image.Animation) **decodeTiffAnimation**(List&lt;int&gt; bytes);<br>
  _Decode a multi-image TIFF file. If the TIFF doesn't have multiple images, the animation will contain a single image._<br>
  - **bytes**: The contents of the TIFF file.<br>
  Returns: the decoded Animation.

<br>

## Format Encoding Functions
*Generic Encoding Functions*
- List&lt;int&gt; **encodeNamedImage**(Image image, String name);<br>
  _Identify the format of the image and encode it with the appropriate encoder._<br>
  - **image**: The image to encode.<br>
  - **name**: The name of the image, used to derive the format to encode with from the extension.<br>
  Returns: the encoded bytes.

*Format-Specific Encoding Functions*
- List&lt;int&gt; **encodeGif**(Image image);<br>
  _Encode an image with the GIF format._<br>
  - **image**: The image to encode.<br>
  Returns: the encoded bytes.

- List&lt;int&gt; **encodeGifAnimation**(Animation image);<br>
  _Encode an animation with the animated GIF format._<br>
  - **image**: The animation to encode.<br>
  Returns: the encoded bytes.

- List&lt;int&gt; **encodeJpg**(Image image, {int quality: 100});<br>
  _Encode an image with the JPEG format._<br>
  - **image**: The image to encode.<br>
  - **quality**: The JPEG quality, in the range [0, 100] where 100 is highest quality.<br>
  Returns: the encoded bytes.
  
- List&lt;int&gt; **encodePng**(Image image, {int level: 6});<br>
  _Encode an image with the PNG format._<br>
  - **image**: The image to encode.<br>
  - **level**: The compression level, in the range [0, 9] where 9 is the most compressed.<br>
  Returns: the encoded bytes.
  
- List&lt;int&gt; **encodeTga**(Image image);<br>
  _Encode an image with the Targa format._<br>
  - **image**: The image to encode.<br>
  Returns: the encoded bytes.


## Font / String Drawing Functions

- Image **drawChar**(Image dst, BitmapFont font, int x, int y, String string, {int color: 0xffffffff});<br>
  _Draw a single character with the given font._<br>
  _Returns the modified image._

- Image **drawString**(Image image, BitmapFont font, int x, int y, String string, {int color: 0xffffffff});<br>
  _Draw the string with the given font._<br>
  _Returns the modified image._<br>
  Example, draw the string "Hello" starting at pixel 50,50, using the built-in 24-pt Arial font:<br>
  _drawString(image, arial_24, 50, 50, "Hello");_<br>
  ![](http://brendan-duncan.github.io/images/font_zip_xml.jpg)

- BitmapFont **readFontZip**(List&lt;int&gt; bytes);<br>
  _Load a BitmapFont from a zip file._<br>
  _Returns the decoded font._
  
- BitmapFont **readFont**(String fnt, Image page);<br>
  _Load a BitmapFont from a font file and image._<br>
  _Returns the decoded font._



## Image Filter / Modification Functions

Most filter functions modify images in-place, and return that image to make chaining functions easier.  A few functions work on a copy of the input image, returning the modified copy.  Those functions will be prefixed with the name 'copy'.<br>

- Image **adjustColor**(Image src, {int blacks, int whites, int mids,
                  double contrast, double saturation, double brightness,
                  double gamma, double exposure, double hue, double amount});<br>
  _Adjust the color of the [src] image using various color transformations._<br>
  - **src**: The image to modify.<br>
  - **blacks**: [todo document]<br>
  - **whites**: [todo document]<br>
  - **mids**: [todo document]<br>
  - **contrast**: [todo document]<br>
  - **saturation**: Scale the saturation of the image, where saturation 1.0 is the fully saturated color and saturation 0.0 is fully unsaturated (grayscale) color.<br>
  - **brightness**: A linear multiplier for the RGB color values, brightens (> 1) or dims (< 0) the image.  Default: 1.0.<br>
  - **exposure**: an exponential multiplier for the RGB color values, as RGB *= pow(2, exposure). Default: 0.0.<br>
  - **gamma**: An exponential multiplier for the RGB color values, as RGB = pow(RGB, gamma).  A gamma > 1 darkens the image, and gamma < 1 brightens the image. Default: 1.0<br>
  - **hue**: Offset the hue of the image, specified in degrees in the range [0, 360]. Default: 0.0<br>
  - **amount**: The strength that this filter is applied to the image, where 1.0 indicates the filter has full effect, and 0.0 has no effect (the original image is returned unmodified).  Default: 1.0.<br>
  _Returns: The modified [src] image._<br>
  ![](http://brendan-duncan.github.io/images/adjustColor_saturation.png)

- Image **brightness**(Image src, int brightness);<br>
  _Adjust the brightness of the image (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/brightness.png)
  
- Image **bumpToNormal**(Image src, {num strength = 2.0});<br>
  _Generate a normal map from a height-field bump image._<br>
  _Returns a new image._<br>
  
- Image **colorOffset**(Image src,
                 {int red = 0, int green = 0, int blue = 0, int alpha = 0}) {;<br>
  _Apply an offset to the colors of the image (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/colorOffset.png)
  
- Image **contrast**(Image src, num contrast);<br>
  _Apply the Contrast convolution filter to the image (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/contrast.png)
  
- Image **convolution**(Image src, List\<num> filter, {num div = 1.0, num offset = 0.0});<br>
  _Apply a convolution filter to the image (in place)._<br>
  _Returns the modified image._<br>
  
- Image **copyCrop**(Image src, int x, int y, int w, int h);<br>
  _Create a cropped copy of the image._<br>
  _Returns a new image._<br>

- Image **copyInto**(Image dst, Image src, {int dstX, int dstY, int srcX, int srcY, int srcW, int srcH, bool blend = true});<br>
  _Copy an area of the src image into dst._<br>
  _Returns the modified dst image._<br>
  ![](http://brendan-duncan.github.io/images/copyInto.png)

- Image **copyRectify**(Image src, {Point topLeft, Point topRight, Point bottomLeft, Point bottomRight, Image toImage});<br>
  _Returns a copy of the [src] image, where the given rectangle has been mapped to the full image._<br>
  
- Image **copyResize**(Image src, {int width, int height, Interpolation interpolation = Interpolation.nearest});<br>
  _Create a resized copy of the image._<br>
  _If width or height are -1, it will be calculated by maintaining the aspect ratio of the original image._<br>
  _**Interpolation**: nearest, linear, cubic_<br>
  _Returns a new image._<br>
  ![](http://brendan-duncan.github.io/images/copyResize.png)

- Image **copyResizeCropSquare**(Image src, int size);<br>
  _Returns a resized and square cropped copy of the [src] image of [size] size._<br>

- Image **copyRotate**(Image src, num angle, {Interpolation interpolation = Interpolation.nearest});<br>
  _Returns a copy of the [src] image, rotated by [angle] degrees._<br>
  _Returns a new image._<br>
  ![](http://brendan-duncan.github.io/images/rotate_45.png)
  
- Image **drawCircle**(Image image, int x0, int y0, int radius, int color);<br>
  _Draw a circle (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/drawShapes.png)
  
- Image **drawImage**(Image dst, Image src, {int dstX, int dstY, int srcX, int srcY, int srcW, int srcH, bool blend = true});<br>
  _Draw the src image onto dst._<br>
  _Returns the modified dst image._<br>
  ![](http://brendan-duncan.github.io/images/copyInto.png)

- Image **drawLine**(Image image, int x1, int y1, int x2, int y2, int color, {bool antialias = false, num thickness = 1});<br>
  _Draw a line (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/drawShapes.png)
  
- Image **drawPixel**(Image image, int x, int y, int color, [int opacity = 0xff]);<br>
  _Draw a single pixel into the image, applying alpha and opacity blending (in place)._<br>
  _Returns the modified image._<br>
  
- Image **drawRect**(Image image, int x1, int y1, int x2, int y2, int color);<br>
  _Draw a rectangle (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/drawShapes.png)
  
- Image **dropShadow**(Image src, int hshadow, int vshadow, int blur,
                   {int shadowColor = 0x000000a0});<br>
  _Create a drop-shadow effect._<br>
  _Returns a new image._<br>
  ![](http://brendan-duncan.github.io/images/dropShadow-5.png)

- Image **emboss**(Image src);<br>
  _Apply the Emboss convolution filter (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/emboss.png)

- Image **fill**(Image image, int color);<br>
  _Fill the image with the given color (in place)._<br>
  _Returns the modified image._<br>
  
- Image **fillFlood**(Image src, int x, int y, int color, {num threshold = 0.0, bool compareAlpha = false});<br>
  _Fill the 4-connected shape containing [x],[y] in the image [src] with the given [color]._<br>
  _Returns the modified image._<br>
  
- Image **fillRect**(Image src, int x1, int y1, int x2, int y2, int color);<br>
  _Fill a rectangle with the given color (in place)._<br>
  _Returns the modified image._<br>

- List&lt;int&gt; **findTrim**(Image src, {int mode = TRIM_TRANSPARENT, sides = TRIM_ALL});<br>
  _Find the crop area to be used by the trim function._<br>
  _Returns the coordinates as [x, y, width, height]._<br>

- Image **flip**(Image src, Flip mode);<br>
  _Flip the image with Flip.horizontal, Flip.vertical, or Flip.both (in place)._<br>
  _Returns the modified image._<br>
  
- Image **gaussianBlur**(Image src, int radius);<br>
  _Blur the image (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/gaussianBlur.png)
  
- Image **grayscale**(Image src);<br>
  _Convert the colors of the image to grayscale (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/grayscale.png)

- Image **invert**(Image src);<br>
  _Invert the colors of the image (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/invert.png)

- Image **noise**(Image image, double sigma, {NoiseType type = NoiseType.gaussian, math.Random random});<br>
  _Add random noise to pixel values (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/noise_poisson.png)

- Image **normalize**(Image src, int minValue, int maxValue);<br>
  _Linearly normalize the pixel values of the image (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/normalize.png)
  
- Image **pixelate**(Image src, int blockSize, {PixelateMode mode = PixelateMode.upperLeft});<br>
  _Pixelate the [src] image.
[blockSize] determines the size of the pixelated blocks.
If [mode] is [PixelateMode.upperLeft] then the upper-left corner of the block will be used for the block color. Otherwise if [mode] is [PixelateMode.average], the average of all the pixels in the block will be used for the block color._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/PIXELATE_AVERAGE.png)

- Image **quantize**(Image src, {int numberOfColors = 256, QuantizeMethod method = QuantizeMethod.neuralNet});<br>
  _Reduces the number of colors in the image to the given amount._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/quantize.png)
  
- Image **remapColors**(Image src,
    { Channel red = Channel.red,
      Channel green = Channel.green,
      Channel blue = Channel.blue,
      Channel alpha = Channel.alpha});<br>
  _Remap the color channels of the image.
[red], [green], [blue] and [alpha] should be set to one of the following:
 [Channel.red], [Channel.green], [Channel.blue], [Channel.alpha], or [Channel.luminance]. For example,
**remapColors(src, red: Channel.green, green: Channel.red)**
will swap the red and green channels of the image.
**remapColors(src, alpha: Channel.luminance)**
will set the alpha channel to the luminance (grayscale) of the image.._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/remapColors.png)

- Image **sepia**(Image src, {num amount: 0.8});<br>
  _Filter the image colors using sepia tone._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/sepia.png)

- Image **smooth**(Image src, num w);<br>
  _Apply a smooth convolution filter to the image (in place)._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/smooth.png)

- Image **sobel**(Image src, {double amount: 1.0});<br>
  _Apply a sobel edge detection filter to the image (in place)._<br>
  - **amount**: The strength that this filter is applied to the image, where 1.0 indicates the filter has full effect, and 0.0 has no effect (the original image is returned unmodified).  Default: 1.0.<br>
  _Returns: The modified [src] image._<br>
  ![](http://brendan-duncan.github.io/images/sobel.png)

- Image **vignette**(Image src, {num start: 0.3, num end: 0.8, num amount: 0.8});<br>
  _Darkens the edges of the image using a elliptical vignette filter._<br>
  _Returns the modified image._<br>
  ![](http://brendan-duncan.github.io/images/vignette.png)
  