== dvd_info / dvd_eject ==

The dvd_eject program will either eject a tray or close it, and wait for its status to be ready (depending on OS support).

'''Syntax:'''

<pre>
$ dvd_eject <device>
</pre>

The optical disc drive will use the default name for its OS.

When closing the tray, dvd_eject will wait for the drive to be in a "ready" state before exiting.

'''Sample open tray:'''

<pre>
$ dvd_eject 
[Open Drive Tray]
* Device: /dev/sr0
* Prepping crew, sir ... at your command!
* Docking port status: closed
* Releasing docking clamps ...
* Leaving space dock ...
* Awaiting clearance for warp speed, captain ... engaging at warp 5.1 sir!
</pre>

'''Sample close tray:'''

<pre>
dvd_eject -t
[Close Drive Tray]
* Device: /dev/sr0
* Prepping crew, sir ... at your command!
* Docking port status: open
* Shuttle cleared for docking!
* Steady as she goes ...
* Steady as she goes ...
* Steady as she goes ...
* Steady as she goes ...
* Steady as she goes ...
* Steady as she goes ...
* Steady as she goes ...
* Steady as she goes ...
* Steady as she goes ...
* Steady as she goes ...
* Scanning Deck C section 55 for anomalies ... all systems go!
* Welcome to the station! Enjoy your stay.
</pre>