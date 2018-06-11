== dvd_info / dvd_info / Sample OGM Chapter Format ==

The [[https://www.bunkus.org/videotools/ogmtools/|ogmtools]] package includes a program called [[https://www.bunkus.org/videotools/ogmtools/dvdxchap.1.html|dvdxchap]] which will output a list of chapters in a format that can then be used by [[mkvmerge|https://mkvtoolnix.download/doc/mkvmerge.html#mkvmerge.chapters]] simple chapter format.

dvd_info provides the same functionality, when the --ogm argument is passed. By default, dvd_info will display the longest track, and the track number can be overriden using the --track argument.

Sample output:

<pre>
CHAPTER01=00:00:00.000
CHAPTER01NAME=Chapter 01
CHAPTER02=00:21:34.534
CHAPTER02NAME=Chapter 02
CHAPTER03=00:42:02.234
CHAPTER03NAME=Chapter 03
CHAPTER04=01:03:22.234
CHAPTER04NAME=Chapter 04
CHAPTER05=01:24:04.234
CHAPTER05NAME=Chapter 05
CHAPTER06=01:44:49.234
CHAPTER06NAME=Chapter 06
</pre>

If the content was saved to a filename chapters.txt, mkvmerge can then import it:

<pre>
mkvmerge -o dvd_video.mkv --chapters chapters.txt dvd_video.vob
</pre>