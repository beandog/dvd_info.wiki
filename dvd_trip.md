dvd_trip is a small DVD ripper using [https://mpv.io/ libmpv] as its backend. It is intentionally light on features. If you need more advanced functionality, recommend to use [https://handbrake.fr/ HandBrake] instead, which comes with its own command-line ripper (HandBrakeCLI).

See also ''man dvd_trip''

== Source ==

The DVD source can be an optical disc in a drive, a device name, an image of the disc (ISO), or a directory. With no argument, it use the operating system's default DVD device.

<pre>
dvd_rip
dvd_rip /dev/sr0
dvd_rip dvd_video.iso
dvd_rip ~/Videos/DVD/
</pre>