# Overview

***

iCAD MQTT Consumer listens to a MQTT broker for transmissions from [Trunk Recorder](https://github.com/robotastic/trunk-recorder) utilizing the [MQTT Status Plugin](https://github.com/taclane/trunk-recorder-mqtt-status)

### Basic Process

This consumer will then process the **WAV** audio file. 
* Sending **M4A** to OpenMHZ.
* Sending **M4A** to Broadcastify Calls
* Sending **WAV** to one or more RDIO instances
* Sending **JSON** to [iCAD Player](https://github.com/TheGreatCodeholio/icad_player) (WIP)
* Sending **JSON** to [iCAD Alerting](https://github.com/TheGreatCodeholio/icad_alert_api)
* Sending data from the **JSON** to one or more webhooks.

## Features

***

### Audio Compression

Configurable `use_loudnorm`, `sample_rate` and `bitrate` for WAV to M4A audio compression. 

### Tone Extraction

Extract `two_tone`, `long_tone`, `hl_tone` (hi_low) tones from audio and add to Trunk Recorder call metadata. Uses [iCAD Tone Detection](https://github.com/TheGreatCodeholio/icad_tone_detection) 

### Text Transcript from Audio

Sends **WAV** audio file to local running instance of [iCAD Transcription](https://github.com/TheGreatCodeholio/icad_transcript_api) to get a text transcript of the audio. There are many tweaks and configuration options for this. 

### Archiving

Archive the files you select to Google Cloud Storage, AWS S3, SCP to webserver or Copy to local webserver directory. You can configure which files to archive and how long you want that archive to persist. Files older than `archive_days` days are deleted. These archived files are used for other processes down the line such as audio links for [iCAD Alerting](https://github.com/TheGreatCodeholio/icad_alert_api) and storage for [iCAD Player](https://github.com/TheGreatCodeholio/icad_player) (WIP).

### Sending to Web Players

Send audio to different services or web players. Supports multiple [RDIO](https://github.com/chuot/rdio-scanner) instances. OpenMHZ Upload, Broadcastify Calls Upload and [iCAD Player](https://github.com/TheGreatCodeholio/icad_player) (WIP)

### Alerting

Send **JSON** Metadata to a running instance of [iCAD Alerting](https://github.com/TheGreatCodeholio/icad_alert_api) to send alerts when the metadata matches your trigger conditions. This includes tones and transcript filters by keyword. 

### Webhooks

Trigger a webhook when a file is processed and post a customized body and headers to a URL. Support more than one webhook.