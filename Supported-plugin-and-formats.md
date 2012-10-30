The following plugins are part of soundKonverter. They enable the use of the listed formats through so called backends. Backends are programs doing the actual conversion in the background. In order to use them they must first be installed. See [Installing backends](Installing backends) for more details on this. Since you won't need all backends you can look through the tables to see which backends you really need.  
File formats are printed bold if the plugin in the same row is the preferred one.

### Encoders and decoders

<table width="100%">
  <tr>
    <th width="20%">Plugin</th>
    <th>Encode</th>
    <th>Decode</th>
  </tr>
  <tr>
    <td>faac</td>
    <td><b>aac</b>, <b>m4a</b></td>
    <td><b>aac</b>, <b>m4a</b></td>
  </tr>
  <tr>
    <td>ffmpeg</td>
    <td>ogg vorbis, mp3, flac, wma, aac, m4a, ac3, alac, mp2, amr nb</td>
    <td>ogg vorbis, mp3, flac, wma, aac, ac3, alac, mp2, sad, als, amr nb, amr wb, ape, speex, m4a, mp1, musepack, shorten, tta, wavpack, ra, 3gp, rm, avi, mkv, ogv, mpeg, mov, mp4, flv, wmv, rv</td>
  </tr>
  <tr>
    <td>flac</td>
    <td><b>flac</b></td>
    <td><b>flac</b></td>
  </tr>
  <tr>
    <td>lame</td>
    <td><b>mp3</b></td>
    <td>mp2, <b>mp3</b></td>
  </tr>
  <tr>
    <td>mplayer</td>
    <td></td>
    <td>ogg vorbis, mp3, flac, wma, aac, ac3, alac, mp2, sad, als, amr nb, amr wb, ape, speex, m4a, mp1, musepack, shorten, tta, wavpack, ra, 3gp, rm, avi, mkv, ogv, mpeg, mov, mp4, flv, wmv, rv</td>
  </tr>
  <tr>
    <td>neroaac</td>
    <td>m4a</td>
    <td>m4a</td>
  </tr>
  <tr>
    <td>timidity</td>
    <td></td>
    <td>midi, mod</td>
  </tr>
  <tr>
    <td>fluidsynth</td>
    <td></td>
    <td>midi, mod</td>
  </tr>
  <tr>
    <td>vorbistools</td>
    <td><b>ogg vorbis</b></td>
    <td><b>ogg vorbis</b></td>
  </tr>
  <tr>
    <td>twolame</td>
    <td>mp2</td>
    <td></td>
  </tr>
  <tr>
    <td>musepack</td>
    <td>musepack</td>
    <td>musepack</td>
  </tr>
  <tr>
    <td>flake</td>
    <td>flac</td>
    <td></td>
  </tr>
  <tr>
    <td>mac</td>
    <td>ape</td>
    <td>ape</td>
  </tr>
  <tr>
    <td>shorten</td>
    <td>shorten</td>
    <td>shorten</td>
  </tr>
  <tr>
    <td>wavpack</td>
    <td>wavpack</td>
    <td>wavpack</td>
  </tr>
  <tr>
    <td>ttaenc</td>
    <td>tta</td>
    <td>tta</td>
  </tr>
  <tr>
    <td title="Available as of version 2.0.0">sox</td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>speex</td>
    <td>speex</td>
    <td>speex</td>
  </tr>
</table>

### Filters

<table width="100%">
  <tr>
    <th width="20%">Plugin</th>
    <th>Effects</th>
  </tr>
  <tr>
    <td>sox</td>
    <td>sample rate, sample size, channels, normalize, bass, treble</td>
  </tr>
</table>

### Replay Gain calculators

<table width="100%">
  <tr>
    <th width="20%">Plugin</th>
    <th>Formats</th>
  </tr>
  <tr>
    <td>aacgain</td>
    <td>aac, mp3</td>
  </tr>
  <tr>
    <td>metaflac</td>
    <td>flac</td>
  </tr>
  <tr>
    <td>mp3gain</td>
    <td>mp3</td>
  </tr>
  <tr>
    <td>vorbisgain</td>
    <td>ogg vorbis</td>
  </tr>
  <tr>
    <td>wvgain</td>
    <td>wavpack</td>
  </tr>
  <tr>
    <td>mpcgain</td>
    <td>musepack</td>
  </tr>
</table>

### CD rippers

<table width="100%">
  <tr>
    <th>Plugin</th>
  </tr>
  <tr>
    <td>cdparanoia</td>
  </tr>
</table>
