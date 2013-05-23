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
    <td><b>aac<sup><a href="#foot_aac">1</a></sup></b>, <b>m4a/aac<sup><a href="#foot_m4a_aac">2</a></sup></b></td>
    <td><b>aac<sup><a href="#foot_aac">1</a></sup></b>, <b>m4a/aac<sup><a href="#foot_m4a_aac">2</a></sup></b></td>
  </tr>
  <tr>
    <td>ffmpeg</td>
    <td>ogg vorbis, mp3, flac, wma, aac<sup><a href="#foot_aac">1</a></sup>, m4a/aac<sup><a href="#foot_m4a_aac">2</a></sup>, m4a/alac<sup><a href="#foot_m4a_alac">3</a></sup>, ac3, mp2, amr nb</td>
    <td>ogg vorbis, mp3, flac, wma, aac<sup><a href="#foot_aac">1</a></sup>, m4a/aac<sup><a href="#foot_m4a_aac">2</a></sup>, m4a/alac<sup><a href="#foot_m4a_alac">3</a></sup>, ac3, mp2, sad, als, amr nb, amr wb, ape, speex, mp1, musepack, shorten, tta, wavpack, ra, 3gp, rm, avi, mkv, ogv, mpeg, mov, mp4, flv, wmv, rv</td>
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
    <td>libav</td>
    <td>ogg vorbis, mp3, flac, wma, aac<sup><a href="#foot_aac">1</a></sup>, m4a/aac<sup><a href="#foot_m4a_aac">2</a></sup>, m4a/alac<sup><a href="#foot_m4a_alac">3</a></sup>, ac3, mp2, amr nb</td>
    <td>ogg vorbis, mp3, flac, wma, aac<sup><a href="#foot_aac">1</a></sup>, m4a/aac<sup><a href="#foot_m4a_aac">2</a></sup>, m4a/alac<sup><a href="#foot_m4a_alac">3</a></sup>, ac3, mp2, sad, als, amr nb, amr wb, ape, speex, mp1, musepack, shorten, tta, wavpack, ra, 3gp, rm, avi, mkv, ogv, mpeg, mov, mp4, flv, wmv, rv</td>
  </tr>
  <tr>
    <td>mplayer</td>
    <td></td>
    <td>ogg vorbis, mp3, flac, wma, aac<sup><a href="#foot_aac">1</a></sup>, m4a/aac<sup><a href="#foot_m4a_aac">2</a></sup>, m4a/alac<sup><a href="#foot_m4a_alac">3</a></sup>, ac3, mp2, sad, als, amr nb, amr wb, ape, speex, mp1, musepack, shorten, tta, wavpack, ra, 3gp, rm, avi, mkv, ogv, mpeg, mov, mp4, flv, wmv, rv</td>
  </tr>
  <tr>
    <td>neroaac</td>
    <td>m4a/aac<sup><a href="#foot_m4a_aac">2</a></sup></td>
    <td>m4a/aac<sup><a href="#foot_m4a_aac">2</a></sup></td>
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
    <td>opustools<sup><a href="#foot_2.0.0">4</a></sup></td>
    <td>opus</td>
    <td>opus</td>
  </tr>
  <tr>
    <td>speex</td>
    <td>speex</td>
    <td>speex</td>
  </tr>
  <tr>
    <td>sox<sup><a href="#foot_2.0.0">4</a></sup></td>
    <td>ogg vorbis, mp3, flac, mp2, 8svx, aiff, amr nb, amr wb<sup><a href="#foot_sox_amr_wb_enc">5</a></sup></td>
    <td>ogg vorbis, mp3, flac, mp2, 8svx, aiff, amr nb, amr wb</td>
  </tr>
</table>

### Filters<sup><a href="#foot_2.0.0">4</a></sup>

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
    <td>m4a/aac<sup><a href="#foot_m4a_aac">2</a></sup>, mp3</td>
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

***

<a name="foot_aac"></a>1: A file containing an aac stream without a container  
<a name="foot_m4a_aac"></a>2: An m4a container file with an aac stream; was referred to as "m4a" before version 2.0.0  
<a name="foot_m4a_alac"></a>3: An m4a container file with an alac stream; was referred to as "alac" before version 2.0.0  
<a name="foot_2.0.0"></a>4: Available as of version 2.0.0  
<a name="foot_sox_amr_wb_enc"></a>5: There is currently no way to check if sox was compiled with amr wb encoding support so it is always enabled even though it might not work. Please check the log file in case of an error.  