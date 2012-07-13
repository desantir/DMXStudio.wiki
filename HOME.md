# DMXStudio

**What Does It Do**

DMXStudio is a Windows based DMX controller that is designed to automate lighting scenes and music.  An entire show of lighting and music can be pre-programmed to run unattended.  The software is focused on automation of various lighting and sound tasks that can be controlled with a simple mobile device (phone, tablet, laptop).  

All fixture programming is done via a simple text-based UI.  Once you get used to the UI it is lightening fast - after all the lights and music do all the talking.

**Features**

- Controls DMX fixtures in a single DMX universe
- Use music intensity and beat detection to change light effects
- Provides a mobile-friendly user interface
- Plays music tracks from Spotify (via add-on)
- Coordinates lighting scenes with music

**More Information**

[Mobile Controller](https://github.com/desantir/DMXStudio/wiki/Mobile-Controller) |
[Music Controller](https://github.com/desantir/DMXStudio/wiki/Music-Controller) |
[Server UI](https://github.com/desantir/DMXStudio/wiki/Server-Interface) |
[Fixture Files](https://github.com/desantir/DMXStudio/wiki/Fixture-Files) |
[Hardware Interface](https://github.com/desantir/DMXStudio/wiki/Hardware-Interface)

**What is DMX**

DMX is a robust protocol that controls stage lighting and effects. 

There are many in depth discussions of DMX - [Wikipedia DMX512](http://en.wikipedia.org/wiki/DMX512) is a good place to start.  

**What is Next**

- Additional music controllers (Rdio, Rhapsody, etc)
- Improved music-controlled lighting algorithms
- Improved sound output and analysis (beat detection, BPM, etc)
- Full fledged GUI for fixture programming (possibly web-based)
- Improved reliability (restart on failure, better MTBF)
- Support for additional DMX controllers
- The list is endless ...

**Technologies**

If nothing else the code can be used as examples (good or bad) of various Windows's interfaces and audio algorithms, including:

- Audio capture
- Audio playback
- Windows HTTP server
- FFT algorithm
- DLLs
- DMX USB interface
- Moving fixture animations

**Background**

This started out as a simple hardware experiment which quickly became less about the hardware and more about the cool stuff you can do in software - especially with information about fixtures and music.  Compared with the low-end Chauvet controller I started using, this software is like rocket science.  This software author is not a stage lighting or music expert so appologies if the program is not up to latest standards in lighting and audio control.

**Platform**

The software is written in C++ for Microsoft Windows and uses MFC.

**What Do You Need To Use This**

- About $20 to create the USB DMX interface
- The cost of DMX fixture(s) and cables
- Spotify premium service if you want the music controller





