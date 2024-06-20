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

### M4A Compression

- **m4a_enabled**: 
  - *Type*: `int`
  - *Description*: Indicates whether M4A compression is enabled. 
    - `0`: Disable M4A compression.
    - `1`: Enable M4A compression.

- **m4a_sample_rate**: 
  - *Type*: `int`
  - *Default*: `16000`
  - *Description*: The sample rate for the M4A output file in Hz.

- **m4a_bitrate**: 
  - *Type*: `int`
  - *Default*: `96`
  - *Description*: The bitrate for the M4A output file in kbps.

- **m4a_normalization**: 
  - *Type*: `bool`
  - *Default*: `false`
  - *Description*: Indicates whether to normalize the M4A output file. 
    - `false`: Do not normalize.
    - `true`: Normalize.

### MP3 Compression

- **mp3_enabled**: 
  - *Type*: `int`
  - *Description*: Indicates whether MP3 compression is enabled. 
    - `0`: Disable MP3 compression.
    - `1`: Enable MP3 compression.

- **mp3_sample_rate**: 
  - *Type*: `int`
  - *Default*: `16000`
  - *Description*: The sample rate for the MP3 output file in Hz.

- **mp3_bitrate**: 
  - *Type*: `int`
  - *Default*: `96`
  - *Description*: The bitrate for the MP3 output file in kbps.

- **mp3_normalization**: 
  - *Type*: `bool`
  - *Default*: `false`
  - *Description*: Indicates whether to normalize the MP3 output file. 
    - `false`: Do not normalize.
    - `true`: Normalize.
