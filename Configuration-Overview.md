iCAD TR MQTT Consumer requires a configuration file to run. It is located in `etc/config.json` from the root of where you cloned the repo.


# Configuration Basics

The configuration is in **JSON** format. There are different level of the configuration. 


## Global Level

This is the top level of keys in the JSON configuration file. These keys hold global settings, such as `log_level` or `mqtt` configurations. The `systems` key is also at this level and contains configurations for individual systems.

```
{
    // Global Level
    "log_level": 1,
    "temp_file_path": "/dev/shm",
    "mqtt": { ... },
    "systems": { ... }

}
```

## System Level

The system level is defined under the global systems key. Each system is represented by an object whose key is the `short_name` from Trunk Recorder. This object holds all the settings specific to that system.

```
{
    "systems": {
        "example-system": {

        // System Level
        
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

Each key under "example-system" represents a specific configuration category for the system. Replace "example-system" with the actual `short_name` of your system as defined in Trunk Recorder.
