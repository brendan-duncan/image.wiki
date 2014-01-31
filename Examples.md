**Load a jpeg, resize it, and save it as a png**

    import 'dart:io' as Io;
    import 'package:image/image.dart';
    void main() {
      // Read a jpeg image from file.
      Image image = decodeJpg(new Io.File('test.jpg').readAsBytesSync());

      // Resize the image to a 120x? thumbnail (maintaining the aspect ratio).
      Image thumbnail = copyResize(image, 120);
    
      // Save the thumbnail as a PNG.
      new Io.File('out/thumbnail-test.png')
            ..writeAsBytesSync(encodePng(thumbnail));
    }

**Create an image, draw some text, save it as a png**

    import 'dart:io' as Io;
    import 'package:image/image.dart';
    void main() {
      // Create an image
      Image image = new Image(320, 240);
      
      // Fill it with a solid color (blue)
      fill(image, getColor(0, 0, 255));
      
      // Draw some text using 24pt arial font
      drawString(image, arial_24, 0, 0, 'Hello World');
      
      // Draw a line
      drawLine(image, 0, 0, 320, 240, getColor(255, 0, 0), thickness: 3);
      
      // Blur the image
      gaussianBlur(image, 10);
      
      // Generate a PNG
      List<int> png = encodePng(image);
      
      // Save it to disk
      new Io.File('test.png')
            ..writeAsBytesSync(png);
    }

**Map the grayscale of the image to its alpha channel**

    Image grayscaleAlpha(Image image) {
        // Make sure the image is in RGBA format.
        image.format = Image.RGBA;
        // Map the LUMINANCE (grayscale) of the image to the alpha channel.
        return remapColors(image, alpha: LUMINANCE);
    }

**Save the frames from a WebP animation to PNG files**

    import 'dart:io' as Io;
    import 'package:image/image.dart';
    void main() {
      List<int> bytes = new Io.File('BladeRunner.webp').readAsBytesSync();
      Animation anim = new WebPDecoder().decodeAnimation(bytes);
      for (int i = 0; i < anim.numFrames; ++i) {
        AnimationFrame frame = anim[i];
        new Io.File('BladeRunner_$i.png')
              ..writeAsBytesSync(encodePng(frame.image));
      }
    }

** Load a directory of images, auto-trim the first image, and apply the trim to all subsequent images. **

    import 'dart:io' as Io;
    import 'package:image/image.dart';
    void main(List<String> argv) {
      String path = argv[0];
      Io.Directory dir = new Io.Directory(path);
      List files = dir.listSync();
      List<int> trimRect;
      for (var f in files) {
        if (f is! Io.File) {
          continue;
        }
        List<int> bytes = f.readBytesSync();
        Image image = decodeNamedImage(bytes, f.path);
        if (image == null) {
          continue;
        }
        if (trimRect == null) {
          trimRect = findTrim(image, mode: TRIM_TRANSPARENT);
        }
        Image trimmed = copyCrop(image, trimRect[0], trimRect[1], trimRect[2], trimRect[3]);
        String name = f.path.split(new RegExp(r'(/|\\)')).last;
        new Io.File('$path/trimmed-$name').writeBytesSync(encodeNamedImage(image, f.path));
      }
    }