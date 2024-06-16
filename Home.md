# Overview

***

iCAD MQTT Consumer listens to a MQTT broker for transmissions from [Trunk Recorder](https://github.com/robotastic/trunk-recorder) utilizing the [MQTT Status Plugin](https://github.com/taclane/trunk-recorder-mqtt-status)

## Requirements

***

* Python 3.10 or higher
  * [icad-tone-detection](https://pypi.org/project/icad-tone-detection/) - 1.4+
  * [paho-mqtt](https://pypi.org/project/paho-mqtt/)
  * [colorama](https://pypi.org/project/colorama/)
  * [google-cloud-storage](https://pypi.org/project/google-cloud-storage/)
  * [boto3](https://pypi.org/project/boto3/)
  * [botocore](https://pypi.org/project/botocore/)
  * [paramiko](https://pypi.org/project/paramiko/)
  * [requests](https://pypi.org/project/requests/)
  * [requests-toolbelt](https://pypi.org/project/requests-toolbelt/)

* Trunk Recorder with MQTT Stats Plugin v5.0+
  * [Trunk Recorder](https://github.com/robotastic/trunk-recorder) rc/v5.0 branch
  * [MQTT Status Plugin](https://github.com/taclane/trunk-recorder-mqtt-status) test/autobuild branch

* MQTT Broker
  * Any MQTT Broker will work, but tweaks may need to be needed to increase message sizes. 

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
