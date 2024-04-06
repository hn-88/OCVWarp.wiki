### Keyboard shortcuts

The keyboard shortcuts available are listed at the bottom of the [readme](https://github.com/hn-88/OCVWarp/blob/master/README.md).

### Command-line support and image sequences

Starting with version 3.10, command-line arguments are supported - exactly three file paths should be supplied, in the correct order - ini file first, the input path next, and output path third. This enables image sequences also to be used for input or output, if arguments are supplied in the correct syntax.

Examples:

```
ocvwarp.exe "c:\Downloads\ocvwarp.ini" "c:\Downloads\input.mp4" "c:\Downloads\output.mp4" 
"OCVWarp-3.10-x64Win10" OCVWarp.ini "C:\Users\user\Downloads\img%03d.jpg" "C:\Users\user\Downloads\imgW%03d.jpg"
(works if fourcc is set to NULL or mjpg in the ini file)
```

### Codecs and formats

The possible fourcc values (indicating output codecs) are listed at [fourcc.txt.](https://github.com/hn-88/OCVWarp/blob/master/build/fourcc.txt) Not all fourccs are supported on all containers (formats). For example, XVID is poorly supported on .mov files. And so on. Since ffmpeg is used by the backend, `ffmpeg -formats` will give you some idea of the supported formats, if you have [ffmpeg](http://ffmpeg.org) installed. 

The [Matroska container](https://en.wikipedia.org/wiki/Matroska) (.mkv) generally supports most codecs or fourccs.

Some known good combinations are  
.avi with XVID - widely compatible   
.mp4 with H264 - better quality for smaller file size  
.mov with MJPEG - large file with high quality 

Or you can just choose `NULL` in the [ini file](https://github.com/hn-88/OCVWarp/blob/master/build/OCVWarp.ini) for the fourcc, the output file will then have the same fourcc as the input file. 

### Audio dubbing
Currently, OCVWarp does not support audio. The output video will not have an audio stream. You can dub audio using many tools like [ffmpeg](https://www.google.com/search?q=dub+audio+without+recompression+with+ffmpeg)

### Angles used for mapping
The current angles used are such that during the Fisheye to Equirectangular (360) conversion, the 0 to 90 degrees comes at the right extreme of the image, as shown using [Paul's fulldome test pattern](http://paulbourke.net/dome/testpattern/) below - the fulldome test pattern

 ![Paul's fulldome test pattern](https://github.com/hn-88/OCVWarpWikiImages/blob/master/Paul1080.jpg?raw=true)

is mapped to the Equirectangular image below by [transform type 3](https://github.com/hn-88/OCVWarp/wiki/Transform-types/) when anglex and angley are set to zero:

 ![Paul's fulldome test pattern after transform type 3](https://github.com/hn-88/OCVWarpWikiImages/blob/master/Paul1080-360-0x-0y.jpg?raw=true)

Unfortunately, doing the reverse transform using [transform type 1](https://github.com/hn-88/OCVWarp/wiki/Transform-types/), again with anglex=angley=0, results in an image which is left-right mirrored as below. Probably this is an issue and must be fixed.

 ![Paul's fulldome test pattern after transform type 3 and then transform 1](https://github.com/hn-88/OCVWarpWikiImages/blob/master/Paul360-0x-0yF.jpg?raw=true)

 