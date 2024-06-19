Audio compression from the WAV Trunk Recorder creates to MP3 or M4A. This can be done with normalization or without by using `mp3_normalization` or `m4a_normalization` . You can also configure the sample rate using `m4a_sample_rate` or `mp3_sample_rate`. The bitrate as well using `m4a_bitrate` or `mp3_bitrate`.

## Configuration Block

```
{
    "audio_compression": {
        "m4a_enabled": 0,
        "m4a_sample_rate": 16000,
        "m4a_bitrate": 96,
        "m4a_normalization": false,
        "mp3_enabled": 0,
        "mp3_sample_rate": 16000,
        "mp3_bitrate": 96,
        "mp3_normalization": false
    },
}
```

## M4A Compression
M4A Compression is required for some functions.

* `audio_compression`
  * `m4a_enabled`
    * `0` to disabled M4A Compression
    * `1` to enable M4A Compression
  * `m4a_sample_rate`
    * Output sample rate default is `16000`
  * `m4a_bitrate`
    * Output file bitrate, default is `96` (96k)
  * `m4a_normalization`
    * Normalize output file, default is `false`

## MP3 Compression
MP3 Compression is required for some functions.

* `audio_compression`
  * `mp3_enabled`
    * `0` to disabled MP3 Compression
    * `1` to enable MP3 Compression
  * `mp3_sample_rate`
    * Output sample rate default is `16000`
  * `mp3_bitrate`
    * Output file bitrate, default is `96` (96k)
  * `mp3_normalization`
    * Normalize output file, default is `false`
