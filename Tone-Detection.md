Extract tones from the audio from Trunk Recorder using [iCAD Tone Detection](https://github.com/TheGreatCodeholio/icad_tone_detection). Will detect two tone, long tone, and hi low tone in the audio from Trunk Recorder. It will then place the detected tones in the Trunk Recorder metadata JSON. 

## Notes
If you are using [iCAD Alerting](https://github.com/TheGreatCodeholio/icad_alert_api) this will be required. This just extracts the tones from the audio, [iCAD Alerting](https://github.com/TheGreatCodeholio/icad_alert_api) does the heavy lifting my matching the tones to your triggers and sending the alerts.

## Tone Detection Configuration Details
The tone detection configuration section is located in each system block. It allows for configuration of the various aspects of the tone detection library.

## Tone Detection Configuration Block
This block would be located inside a system block for a specific system.

```
"tone_detection": {
    "enabled": 0,
    "allowed_talkgroups": ["*"],
    "matching_threshold": 2,
    "time_resolution": 100,
    "tone_a_min_length": 0.8,
    "tone_b_min_length": 2.8,
    "long_tone_min_length": 2.0,
    "hi_low_interval": 0.2,
    "hi_low_min_alternations": 3
},
```

## Configuration Settings

- **enabled**: 
  - *Type*: `int`
  - *Description*: Indicates whether tone detection is enabled. Set to `1` to enable and `0` to disable.

- **allowed_talkgroups**: 
  - *Type*: `list`
  - *Description*: A list of allowed talkgroups for tone detection. A value of `["*"]` allows all talkgroups.

- **matching_threshold**: 
  - *Type*: `float`
  - *Default*: `2`
  - *Description*: The percentage threshold used to determine if two frequencies are considered a match. For example, a threshold of 2 means that two frequencies are considered matching if they are within 2% of each other.

- **time_resolution**: 
  - *Type*: `int`
  - *Default*: `100`
  - *Description*: The time resolution in milliseconds for the Short-Time Fourier Transform (STFT).

- **tone_a_min_length**: 
  - *Type*: `float`
  - *Default*: `0.8`
  - *Description*: The minimum length in seconds of an A tone for two-tone detections.

- **tone_b_min_length**: 
  - *Type*: `float`
  - *Default*: `2.8`
  - *Description*: The minimum length in seconds of a B tone for two-tone detections.

- **long_tone_min_length**: 
  - *Type*: `float`
  - *Default*: `2.0`
  - *Description*: The minimum length a long tone needs to be to consider it a match.

- **hi_low_interval**: 
  - *Type*: `float`
  - *Default*: `0.2`
  - *Description*: The maximum allowed interval in seconds between two consecutive alternating tones.

- **hi_low_min_alternations**: 
  - *Type*: `int`
  - *Default*: `3`
  - *Description*: The minimum number of alternations for a hi-low warble tone sequence to be considered valid.

