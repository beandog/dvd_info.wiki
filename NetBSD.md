Before using dvd_info, libdvdread must be installed with libdvdcss enabled.

Download [[libdvdcss|https://download.videolan.org/pub/libdvdcss/]] into _/usr/pkgsrc/distfiles_ directory.

Build libdvdread using pkgsrc

* cd /usr/pkgsrc/multimedia/libdvdread
* make PKG_OPTIONS.libdvdread=dvdcss install

Then dvd_info can be configured and installed as normal.