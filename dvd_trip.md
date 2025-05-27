dvd_trip is a small DVD ripper using [https://mpv.io/ libmpv] as its backend. It is intentionally light on features. If you need more advanced functionality, recommend to use [https://handbrake.fr/ HandBrake] instead, which comes with its own command-line ripper (HandBrakeCLI).

See also `man dvd_trip`

The DVD source can be an optical disc in a drive, a device name, an image of the disc (ISO), or a directory. With no argument, it use the operating system's default DVD device.

<pre>
dvd_trip
dvd_trip /dev/sr0
dvd_trip dvd_video.iso
dvd_trip ~/Videos/DVD/
</pre>