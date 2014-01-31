**Load a jpeg, resize it, and save it as a png**

    import 'dart:io' as Io;
    import 'package:image/image.dart';
    void main() {
      // Read a jpeg image from file.
      Image image = readJpg(new Io.File('res/cat-eye04.jpg').readAsBytesSync());

      // Resize the image to a 120x? thumbnail (maintaining the aspect ratio).
      Image thumbnail = copyResize(image, 120);
    
      // Save the thumbnail as a PNG.
      new Io.File('out/thumbnail-cat-eye04.png')
            ..createSync(recursive: true)
            ..writeAsBytesSync(writePng(thumbnail));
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
      List<int> png = writePng(image);
      
      // Save it to disk
      new Io.File('out/test.png')
            ..createSync(recursive: true)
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
      Io.File file = new Io.File('BladeRunner.webp');
      List<int> bytes = file.readAsBytesSync();
      Animation anim = new WebPDecoder().decodeAnimation(bytes);
      for (int i = 0; i < anim.numFrames; ++i) {
        AnimationFrame frame = anim[i];
        List<int> png = new PngEncoder().encode(frame.image);
        new Io.File('BladeRunner_$i.png')
              ..writeAsBytesSync(png);
      }
    }
