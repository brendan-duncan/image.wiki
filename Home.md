**image** is a Dart library providing the ability to load, save and manipulate images in a variety of different file formats, including PNG, JPEG, GIF, WebP.  

The image library has no dependencies on dart:io or dart:html, so you can use the library for both server and web applications.

**Supported Image Formats:**

_Read/Write:_
* PNG
* JPEG
* TGA

_Read Only:_
* GIF
* WebP

##[Examples](https://github.com/brendan-duncan/image/wiki/Examples)

##Format Decoding Functions##

- Image **decodeGif**(List&lt;int&gt; bytes);

  _Decode a GIF formatted image.  Returns the decoded image._

- Animation **decodeGifAnimation**(List&lt;int&gt; bytes);

  _Decode an animated Gif file.  If the gif isn't animated, the animation will contain a single frame with the gif's image.  Returns the decoded animation._

- Image **decodeJpg**(List&lt;int&gt; bytes);

  _Decode a JPEG formatted image.  Returns the decoded image._

- Image **decodeNamedImage**(List&lt;int&gt; bytes, String name);

  _Identify the format of the image and decode it with the appropriate decoder.  Returns the decoded image._
  
- Image **decodePng**(List&lt;int&gt; bytes);

  _Decode a PNG formatted image.  Returns the decoded image._
  
- Image **decodeTga**(List&lt;int&gt; bytes);

  _Decode a Targa formatted image.  Returns the decoded image._

- Image **decodeWebP**(List&lt;int&gt; bytes);

  _Decode a WebP formatted image.  Returns the decoded image._

- Animation **decodeWebPAnimation**(List&lt;int&gt; bytes);

  _Decode an animated WebP file.  If the webp isn't animated, the animation will contain a single frame with the webp's image.  Returns the decoded animation._


##Format Encoding Functions##

- List&lt;int&gt; **encodeJpg**(Image image, {int quality: 100});

  _Encode an image with the JPEG format.  Returns the encoded bytes._

- List&lt;int&gt; **encodeNamedImage**(Image image, String name);

  _Identify the format of the image and encode it with the appropriate encoder.  Returns the encoded bytes._
  
- List&lt;int&gt; **encodePng**(Image image, {int level: 6});

  _Encode an image with the PNG format.  Returns the encoded bytes._
  
- List&lt;int&gt; **encodeTga**(Image image);

  _Encode an image with the Targa format.  Returns the encoded bytes._


##Font / String Drawing Functions##

- Image **drawChar**(Image image, BitmapFont font, int x, int y, String string, {int color: 0xffffffff});

  _Draw a single character with the given font.  Returns the modified image._

- Image **drawString**(Image image, BitmapFont font, int x, int y, String string, {int color: 0xffffffff});

  _Draw the string with the given font.  Returns the modified image._

- BitmapFont **readFontZip**(List&lt;int&gt; bytes);

  _Load a BitmapFont from a zip file.  Returns the decoded font._
  
- BitmapFont **readFont**(String fnt, Image page);

  _Load a BitmapFont from a font file and image.  Returns the decoded font._



##Image Filter / Modification Functions##

- Image **brightness**(Image src, int brightness);

  _Adjust the brightness of the image (in place).  Returns the modified image._
  
- Image **bumpToNormal**(Image src, {double strength: 2.0});

  _Generate a normal map from a height-field bump image.  Returns a new image._
  
- Image **colorOffset**(Image src, int red, int green, int blue, int alpha);

  _Apply an offset to the colors of the image (in place).  Returns the modified image._
  
- Image **contrast**(Image src, num contrast);

  _Apply the Contrast convolution filter to the image (in place).  Returns the modified image._
  
- Image **convolution**(Image src, List&lt;num&gt; filter, num filterDiv, num offset);

  _Apply a convolution filter to the image (in place).  Returns the modified image._
  
- Image **copyCrop**(Image src, int x, int y, int w, int h);

  _Create a cropped copy of the image.  Returns a new image._

- Image **copyInto**(Image dst, Image src,
               {int dstX, int dstY, int srcX, int srcY,
                int srcW, int srcH, bool blend: true});

  _Copy an area of the src image into dst.  Returns a new image._
  
- Image **copyResize**(Image src, int width, [int height = -1, int interpolation = LINEAR]);

  _Create a resized copy of the image.  Returns a new image._
  -__Interpolation__: NEAREST, LINEAR, CUBIC- 
  
- Image **copyRotate**(Image src, num angle, {int interpolation: LINEAR}) {

  _Returns a copy of the [src] image, rotated by [angle] degrees.  Returns a new image._
  
- Image **drawCircle**(Image image, int x0, int y0, int radius, int color);
  
  _Draw a circle (in place).  Returns the modified image._
  
- Image **drawLine**(Image image, int x1, int y1, int x2, int y2, int color,
                     {bool antialias: false, num thickness: 1});

  _Draw a line (in place).  Returns the modified image._
  
- Image **drawPixel**(Image image, int x, int y, int color, [int opacity = 0xff]);

  _Draw a single pixel into the image, applying alpha and opacity blending (in place).  Returns the modified image._
  
- Image **drawRect**(Image image, int x1, int y1, int x2, int y2, int color);
                     
  _Draw a rectangle (in place).  Returns the modified image._
  
- Image **dropShadow**(Image src, int hshadow, int vshadow, int blur,
                   {int shadowColor: 0x000000a0});

  _Create a drop-shadow effect.  Returns a new image._

- Image **emboss**(Image src);

  _Apply the Emboss convolution filter (in place).  Returns the modified image._

- Image **fill**(Image image, int color);

  _Fill the image with the given color (in place).  Returns the modified image._
  
- Image **fillRect**(Image src, int x1, int y1, int x2, int y2, int color);

  _Fill a rectangle with the given color (in place).  Returns the modified image._

- List&lt;int&gt; **findTrim**(Image src, {int mode: TRIM_TRANSPARENT, sides: TRIM_ALL});

  _Find the crop area to be used by the trim function.  Returns the coordinates as [x, y, width, height]._

- Image **flip**(Image src, int mode);

  _Flip the image with FLIP_HORIZONTAL, FLIP_VERTICAL, or FLIP_BOTH (in place).  Returns the modified image._
  
- Image **gaussianBlur**(Image src, int radius);

  _Blur the image (in place).  Returns the modified image._
  
- Image **grayscale**(Image src);

  _Convert the colors of the image to grayscale (in place).  Returns the modified image._

- Image **invert**(Image src);

  _Inver the colors of the image (in place).  Returns the modified image._

- Image **noise**(Image image, double sigma, {int type: NOISE_GAUSSIAN, Math.Random random});

  _Add random noise to pixel values (in place).  Returns the modified image._

- Image **normalize**(Image src, int minValue, int maxValue);

  _Linearly normalize the pixel values of the image (in place).  Returns the modified image._
  
- Image **pixelate**(Image src, int blockSize, {int mode: PIXELATE_UPPERLEFT});

  _Pixelate the image (in place).  Returns the modified image._
  
- Image **remapColors**(Image src, {int red: RED, int green: GREEN, int blue: BLUE, int alpha: ALPHA});

  _Remap the color channels of an image (in place).  Returns the modified image._

- Image **smooth**(Image src, num w);

  _Apply a smooth convolution filter to the image (in place).  Returns the modified image._

