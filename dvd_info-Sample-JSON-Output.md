== dvd_info / dvd_info / Sample JSON Output ==

To make life easier for developers or programmers, [[dvd_info]] can output the same information in JSON.

By default, '''dvd_info --json''' will display all information about all the tracks. You can limit to one track using '''dvd_info --json --track <track>'''.

Sample output:

<code>
{
 "dvd": {
  "title": "BATMAN_BEYOND_SEASON_1_DISC_1",
  "side": 1,
  "tracks": 15,
  "longest track": 6,
  "vmg id": "DVDVIDEO-VMG",
  "video title sets": 4,
  "dvdread id": "e2d45d63d4e26c9792ce5328224fc1fe"
 },
 "tracks": [
  {
   "track": 1,
   "length": "00:21:59.500",
   "msecs": 1319500,
   "vts": 1,
   "ttn": 1,
   "cells": 2,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x81"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:21:59.000",
     "msecs": 1319000,
     "first cell": 1,
     "last cell": 1
    },
    {
     "chapter": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first cell": 2,
     "last cell": 2
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:21:59.000",
     "msecs": 1319000,
     "first sector": 3744,
     "last sector": 465115
    },
    {
     "cell": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first sector": 909502,
     "last sector": 909505
    }
   ]
  },
  {
   "track": 2,
   "length": "00:21:11.500",
   "msecs": 1271500,
   "vts": 1,
   "ttn": 2,
   "cells": 2,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x81"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:21:11.000",
     "msecs": 1271000,
     "first cell": 1,
     "last cell": 1
    },
    {
     "chapter": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first cell": 2,
     "last cell": 2
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:21:11.000",
     "msecs": 1271000,
     "first sector": 465116,
     "last sector": 909501
    },
    {
     "cell": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first sector": 909502,
     "last sector": 909505
    }
   ]
  },
  {
   "track": 3,
   "length": "00:21:59.500",
   "msecs": 1319500,
   "vts": 1,
   "ttn": 3,
   "cells": 2,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x81"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:21:59.000",
     "msecs": 1319000,
     "first cell": 1,
     "last cell": 1
    },
    {
     "chapter": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first cell": 2,
     "last cell": 2
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:21:59.000",
     "msecs": 1319000,
     "first sector": 3744,
     "last sector": 465115
    },
    {
     "cell": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first sector": 909502,
     "last sector": 909505
    }
   ]
  },
  {
   "track": 4,
   "length": "00:21:11.500",
   "msecs": 1271500,
   "vts": 1,
   "ttn": 4,
   "cells": 2,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x81"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:21:11.000",
     "msecs": 1271000,
     "first cell": 1,
     "last cell": 1
    },
    {
     "chapter": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first cell": 2,
     "last cell": 2
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:21:11.000",
     "msecs": 1271000,
     "first sector": 465116,
     "last sector": 909501
    },
    {
     "cell": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first sector": 909502,
     "last sector": 909505
    }
   ]
  },
  {
   "track": 5,
   "length": "00:00:12.000",
   "msecs": 12000,
   "vts": 1,
   "ttn": 5,
   "cells": 1,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x81"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:00:12.000",
     "msecs": 12000,
     "first cell": 1,
     "last cell": 1
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:00:12.000",
     "msecs": 12000,
     "first sector": 0,
     "last sector": 3743
    }
   ]
  },
  {
   "track": 6,
   "length": "01:44:49.734",
   "msecs": 6289734,
   "vts": 2,
   "ttn": 1,
   "cells": 8,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:21:34.534",
     "msecs": 1294534,
     "first cell": 1,
     "last cell": 2
    },
    {
     "chapter": 2,
     "length": "00:20:27.700",
     "msecs": 1227700,
     "first cell": 3,
     "last cell": 4
    },
    {
     "chapter": 3,
     "length": "00:21:20.000",
     "msecs": 1280000,
     "first cell": 5,
     "last cell": 5
    },
    {
     "chapter": 4,
     "length": "00:20:42.000",
     "msecs": 1242000,
     "first cell": 6,
     "last cell": 6
    },
    {
     "chapter": 5,
     "length": "00:20:45.000",
     "msecs": 1245000,
     "first cell": 7,
     "last cell": 7
    },
    {
     "chapter": 6,
     "length": "00:00:00.500",
     "msecs": 500,
     "first cell": 8,
     "last cell": 8
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:00:04.700",
     "msecs": 4700,
     "first sector": 0,
     "last sector": 1576
    },
    {
     "cell": 2,
     "length": "00:21:29.834",
     "msecs": 1289834,
     "first sector": 1577,
     "last sector": 437169
    },
    {
     "cell": 3,
     "length": "00:00:04.700",
     "msecs": 4700,
     "first sector": 437170,
     "last sector": 438746
    },
    {
     "cell": 4,
     "length": "00:20:23.000",
     "msecs": 1223000,
     "first sector": 438747,
     "last sector": 851223
    },
    {
     "cell": 5,
     "length": "00:21:20.000",
     "msecs": 1280000,
     "first sector": 851224,
     "last sector": 1282812
    },
    {
     "cell": 6,
     "length": "00:20:42.000",
     "msecs": 1242000,
     "first sector": 1282813,
     "last sector": 1701894
    },
    {
     "cell": 7,
     "length": "00:20:45.000",
     "msecs": 1245000,
     "first sector": 1701895,
     "last sector": 2121517
    },
    {
     "cell": 8,
     "length": "00:00:00.500",
     "msecs": 500,
     "first sector": 2552645,
     "last sector": 2552648
    }
   ]
  },
  {
   "track": 7,
   "length": "00:21:16.667",
   "msecs": 1276667,
   "vts": 2,
   "ttn": 2,
   "cells": 1,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:21:16.667",
     "msecs": 1276667,
     "first cell": 1,
     "last cell": 1
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:21:16.667",
     "msecs": 1276667,
     "first sector": 2121518,
     "last sector": 2552644
    }
   ]
  },
  {
   "track": 8,
   "length": "00:21:35.033",
   "msecs": 1295033,
   "vts": 2,
   "ttn": 3,
   "cells": 3,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:21:34.534",
     "msecs": 1294534,
     "first cell": 1,
     "last cell": 2
    },
    {
     "chapter": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first cell": 3,
     "last cell": 3
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:00:04.700",
     "msecs": 4700,
     "first sector": 0,
     "last sector": 1576
    },
    {
     "cell": 2,
     "length": "00:21:29.834",
     "msecs": 1289834,
     "first sector": 1577,
     "last sector": 437169
    },
    {
     "cell": 3,
     "length": "00:00:00.500",
     "msecs": 500,
     "first sector": 2552645,
     "last sector": 2552648
    }
   ]
  },
  {
   "track": 9,
   "length": "00:20:28.200",
   "msecs": 1228200,
   "vts": 2,
   "ttn": 4,
   "cells": 3,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:20:27.700",
     "msecs": 1227700,
     "first cell": 1,
     "last cell": 2
    },
    {
     "chapter": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first cell": 3,
     "last cell": 3
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:00:04.700",
     "msecs": 4700,
     "first sector": 437170,
     "last sector": 438746
    },
    {
     "cell": 2,
     "length": "00:20:23.000",
     "msecs": 1223000,
     "first sector": 438747,
     "last sector": 851223
    },
    {
     "cell": 3,
     "length": "00:00:00.500",
     "msecs": 500,
     "first sector": 2552645,
     "last sector": 2552648
    }
   ]
  },
  {
   "track": 10,
   "length": "00:21:20.500",
   "msecs": 1280500,
   "vts": 2,
   "ttn": 5,
   "cells": 2,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:21:20.000",
     "msecs": 1280000,
     "first cell": 1,
     "last cell": 1
    },
    {
     "chapter": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first cell": 2,
     "last cell": 2
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:21:20.000",
     "msecs": 1280000,
     "first sector": 851224,
     "last sector": 1282812
    },
    {
     "cell": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first sector": 2552645,
     "last sector": 2552648
    }
   ]
  },
  {
   "track": 11,
   "length": "00:20:42.500",
   "msecs": 1242500,
   "vts": 2,
   "ttn": 6,
   "cells": 2,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:20:42.000",
     "msecs": 1242000,
     "first cell": 1,
     "last cell": 1
    },
    {
     "chapter": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first cell": 2,
     "last cell": 2
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:20:42.000",
     "msecs": 1242000,
     "first sector": 1282813,
     "last sector": 1701894
    },
    {
     "cell": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first sector": 2552645,
     "last sector": 2552648
    }
   ]
  },
  {
   "track": 12,
   "length": "00:20:45.500",
   "msecs": 1245500,
   "vts": 2,
   "ttn": 7,
   "cells": 2,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:20:45.000",
     "msecs": 1245000,
     "first cell": 1,
     "last cell": 1
    },
    {
     "chapter": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first cell": 2,
     "last cell": 2
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:20:45.000",
     "msecs": 1245000,
     "first sector": 1701895,
     "last sector": 2121517
    },
    {
     "cell": 2,
     "length": "00:00:00.500",
     "msecs": 500,
     "first sector": 2552645,
     "last sector": 2552648
    }
   ]
  },
  {
   "track": 13,
   "length": "00:21:16.667",
   "msecs": 1276667,
   "vts": 2,
   "ttn": 8,
   "cells": 1,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "audio": [
    {
     "track": 1,
     "active": 1,
     "lang code": "en",
     "codec": "ac3",
     "channels": 2,
     "stream id": "0x80"
    }
   ],
   "subtitles": [
    {
     "track": 1,
     "active": 1,
     "lang code": "fr",
     "stream id": "0x20"
    },
    {
     "track": 2,
     "active": 1,
     "lang code": "es",
     "stream id": "0x21"
    }
   ],
   "chapters": [
    {
     "chapter": 1,
     "length": "00:21:16.667",
     "msecs": 1276667,
     "first cell": 1,
     "last cell": 1
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:21:16.667",
     "msecs": 1276667,
     "first sector": 2121518,
     "last sector": 2552644
    }
   ]
  },
  {
   "track": 14,
   "length": "00:00:12.000",
   "msecs": 12000,
   "vts": 3,
   "ttn": 1,
   "cells": 1,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "chapters": [
    {
     "chapter": 1,
     "length": "00:00:12.000",
     "msecs": 12000,
     "first cell": 1,
     "last cell": 1
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:00:12.000",
     "msecs": 12000,
     "first sector": 0,
     "last sector": 4072
    }
   ]
  },
  {
   "track": 15,
   "length": "00:00:21.667",
   "msecs": 21667,
   "vts": 4,
   "ttn": 1,
   "cells": 1,
   "video": {
    "codec": "MPEG2",
    "format": "NTSC",
    "aspect ratio": "4:3",
    "width": 720,
    "height": 480,
    "angles": 1,
    "fps": "29.97"
   },
   "chapters": [
    {
     "chapter": 1,
     "length": "00:00:21.667",
     "msecs": 21667,
     "first cell": 1,
     "last cell": 1
    }
   ],
   "cells": [
    {
     "cell": 1,
     "length": "00:00:21.667",
     "msecs": 21667,
     "first sector": 0,
     "last sector": 7379
    }
   ]
  }
 ]
}
</code>