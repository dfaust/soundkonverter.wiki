soundKonverter is a so called frontend providing an easy to use graphical user interface to convert audio files. It relies on so called backends, programs that can be started in the background to do the actual conversion. So in order to be able to convert files, you need the necessary backends installed. For a list  of all supported backends and their respectively supported file formats, have a look at [Supported plugins and formats](Supported-plugins-and-formats).

### Using the package manager
Some of the backends might be part of your linux distribution, some won't. And this differs between various distributions. So a good start is to check whether the backend you are trying to install is already provided by your distribution.  
All linux distributions have a package manager. Start it and search for the backend you wish to install. Be sure to try different notations if you can't find it straightaway. If you can find it, then install it and you're done (don't forget to restart soundKonverter, though). Otherwise you will have to find a package somewhere else or install it manually.

### Finding additional package repositories
Most linux distributions provide an additional package source where you can find multimedia packages that can't be provided by the distribution directly due to licensing issues. Some examples include:

- openSUSE: [Packman repository](http://en.opensuse.org/Additional_package_repositories#Packman)
- Ubuntu: Repositories universe and multiverse

You should find out whether your distribution provides such a repository because you will find much more packages there useful beyond soundKonverter.

Ubuntu distribution contains following packages, all can be installed by following apt command:

`apt install cdparanoia faac ffmpeg flac flake fluidsynth lame musepack-tools mplayer sox speex timidity twolame vorbisgain wavpack`

For aacgain, libav, mac, mp3gain, musepack, neroaac, opustools, shorten, ttaenc or vorbistools you will most probably need to build them from their sources.

### Installing backends manually
There are some backends you won't find a package for. In order to install them you will need to go to their respective homepage and look for installation instructions:
- aacgain: [http://aacgain.altosdesign.com/](http://aacgain.altosdesign.com/)
- cdparanoia: [http://www.xiph.org/paranoia/](http://www.xiph.org/paranoia/)
- faac: [http://flac.sourceforge.net/](http://flac.sourceforge.net/)
- ffmpeg: [http://ffmpeg.org/](http://ffmpeg.org/)
- flac: [http://flac.sourceforge.net/](http://flac.sourceforge.net/)
- flake: [http://flake-enc.sourceforge.net/](http://flake-enc.sourceforge.net/)
- fluidsynth: [http://sourceforge.net/apps/trac/fluidsynth/](http://sourceforge.net/apps/trac/fluidsynth/)
- lame: [http://lame.sourceforge.net/](http://lame.sourceforge.net/)
- libav: [http://libav.org/](http://libav.org/)
- mac: [http://www.monkeysaudio.com/](http://www.monkeysaudio.com/)
- metaflac: [http://flac.sourceforge.net/](http://flac.sourceforge.net/)
- mp3gain: [http://mp3gain.sourceforge.net/](http://mp3gain.sourceforge.net/)
- mpcgain: [http://musepack.net/](http://musepack.net/)
- mplayer: [http://www.mplayerhq.hu/](http://www.mplayerhq.hu/)
- musepack: [http://musepack.net/](http://musepack.net/)
- neroaac: [http://www.nero.com/eng/technologies-aac-codec.html](http://www.nero.com/eng/technologies-aac-codec.html), note: You need to enter an email address but it won't be checked.
- opustools: [http://opus-codec.org/](http://opus-codec.org/)
- shorten: [http://etree.org/shnutils/shorten/](http://etree.org/shnutils/shorten/)
- sox: [http://sox.sourceforge.net/](http://sox.sourceforge.net/)
- speex: [http://www.speex.org/](http://www.speex.org/)
- timidity: [http://timidity.sourceforge.net/](http://timidity.sourceforge.net/)
- ttaenc: [http://en.true-audio.com/](http://en.true-audio.com/)
- twolame: [http://www.twolame.org/](http://www.twolame.org/)
- vorbisgain: [http://www.vorbis.com/](http://www.vorbis.com/)
- vorbistools: [http://www.vorbis.com/](http://www.vorbis.com/)
- wavpack: [http://www.wavpack.com/](http://www.wavpack.com/)
- wvgain: [http://www.wavpack.com/](http://www.wavpack.com/)
