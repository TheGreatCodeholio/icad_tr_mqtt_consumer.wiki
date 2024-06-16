iCAD TR MQTT Consumer requires a configuration file to run. It is located in `etc/config.json` from the root of where you cloned the repo.


# Configuration Basics

The configuration is in **JSON** format. There are different level of the configuration. 


## Global Level

This is the first level of keys in the JSON configuration file. These key hold the Global data, such as `log_level` or `mqtt` settings. There is also a `systems` key that holds the configuration for systems.

```
{
    #Global Level
    "log_level": 1,
    "temp_file_path": "/dev/shm",
    "mqtt": { ... },
    "systems": { ... }

}
```

## System Level

The system level is a system object under the Global `systems` key. The object has a key that is the systems `short_name` from Trunk Recorder. This is where all of the settings for a system are located. 

```
{
    "systems": {
        "example-system": {
        #System Level
        ""
        "archive": { ... },
        "audio_compression": { ... },
        "icad_tone_detect_legacy": { ... },
        "tone_detection": { ... },
        "transcribe": { ... },
        "openmhz": { ... },
        "broadcastify_calls": { ... },
        "icad_player": { ... },
        "rdio_systems": { ... },
        "icad_alerting": { ... },
        "webhooks": { ... },
        "talkgroup_config": { ... }
        }
    }
}
```