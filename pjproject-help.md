
1. > LoginPreferencesHelp/GuideAbout Trac
1. > WikiTimelineRoadmapBrowse SourceView TicketsSearch
1. > wiki:Getting-Started/Autoconf
1. > UpStart PageIndexHistory
1. > Last modified 14 months ago
1. > Building Linux, *nix, *BSD, and MacOS X Targets with GNU Build Systems
1. > Getting Started
1. > Preparation
1. > Get the source code
1. > Disk Space Requirements
1. > Build Preparation
1. > Build for Desktop
1. > Windows
1. > Linux
1. > MacOS X
1. > Python
1. > Build for Mobile
1. > iOS: Apple iPhone, iPad, and iPod Touch
1. > Android
1. > BlackBerry 10 (BB10)
1. > Windows Mobile
1. > Windows Phone 8.x and UWP
1. > Symbian...
1. > Build for Other
1. > Next: Using the libraries
1. > Running pjsip Applications
1. > Building Application using PJSIP with GNU Tools
1. > Video User's Guide (2.0 onwards)
1. > See Also
1. > Installing OpenSSL on Windows
1. > Using Subversion
1. > Visual Studio Build Configurations
1. > Using Eclipse with PJSIP
1. > S60 3rd Edition devices
1. > Supported Targets
1. > Requirements
1. > Tools and development libraries
1. > Video Support (for 2.0 and above)
1. > Host requirements
1. > Running configure
1. > Using Default Settings
1. > Features Customization
1. > Configuring Debug Version and Other Customizations
1. > Configuring TLS Support
1. > Cross Compilation
1. > Running make
1. > Build Customizations
1. > Optional: Installing PJSIP
1. > Next: Using pjsip libraries in your applications
1. > Supported Targets

1. > The autoconf based GNU build system can be used to build the libraries/applications for the following targets:

1. > Linux/uC-Linux (i386, Opteron, Itanium, MIPS, PowerPC, etc.),
1. > MacOS X (PowerPC),
1. > mingw (i386),
1. > FreeBSD and maybe other BSD's (i386, Opteron, etc.),
1. > RTEMS with cross compilation (ARM, powerpc),
1. > etc.
1. > Requirements

1. > Tools and development libraries

1. > In order to use PJSIP's GNU build system, these typical GNU tools are needed:

1. > GNU make (other make will not work),
1. > GNU binutils for the target, and
1. > GNU gcc for the target.
1. > In addition, the following libraries are optional, but they will be used if they are present:

1. > ALSA header files/libraries (optional) if ALSA support is wanted.
1. > OpenSSL header files/libraries (optional) if TLS support is wanted.
1. > Video Support (for 2.0 and above)

1. > The following components are needed for video:

1. > Linux: Video4Linux2 (v4l2) development library.
1. > ​SDL version 2.0
1. > libyuv (Recommended) for format conversion and video manipulation. Follow the instructions in ticket #1937 (or ticket #1776 if you are using PJSIP 2.5.1 or older). Alternatively, you can use ffmpeg as explained below.
1. > OpenH264 (Recommended): Follow the instructions in ticket #1947 (or ticket #1758 if you use PJSIP before version 2.6). Alternatively, you can use VideoToolbox (only for Mac) or ffmpeg as explained below.
1. > VideoToolbox (for Mac only, supported since PJSIP version 2.7), define this in your config_site.h: #define PJMEDIA_HAS_VID_TOOLBOX_CODEC 1
1. > ​ffmpeg development library. ffmpeg is used for format conversion and video manipulation; as well as video codecs: H.264 (together with libx264) and H263P/H263-1998. So, if you already use libyuv AND H.264 (OpenH264 or VideoToolbox), and you don't need H.263, then this is optional. We tested with ffmpeg version 1.x (1.2.5) to 0.x (from 0.5.1 (from circa 2009) to 0.10). Since #1897 we have added support for ffmpeg 2.8, however note that on applying the ticket, older ffmpeg will no longer be supported. To enable H.264 support in ffmpeg (this is not required if you already have H.264 codec (via OpenH264 or VideoToolbox)):
1. > You need newer releases (October 2011 onwards), and it needs libz too. On Mac OS X: You may need to rebuild libbz2 if you have an old libbz2 for older system.
1. > Build with at least:
1. > $ ./configure --enable-shared --disable-static --enable-memalign-hack
1. >                       # add other options if needed, e.g: optimization, install dir, search path 
1. >                       # particularly CFLAGS and LDFLAGS for x264
1. >                       # to enable H264, add "--enable-gpl --enable-libx264"
1. > $ make && make install
1. > ​libx264. We tested with the latest from git (as of October 2011):
1. > $ ./configure --enable-static      # add options if needed, e.g: optimization, install dir, search path
1. > $ make && make install-lib-static  # default install dir is /usr/local
1. > Optional: ​Qt development SDK for building the video GUI sample. We tested with version 4.6 or later.
1. > without this you can still enjoy video with pjsua console application
1. > Host requirements
