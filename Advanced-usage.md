### Keyboard shortcuts

The keyboard shortcuts available are listed at the bottom of the [readme](https://github.com/hn-88/OCVWarp/blob/master/README.md).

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