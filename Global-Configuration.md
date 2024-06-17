The Global Configuration consists of keys that are used at a Global level.


### Log Level
The `log_level` key takes an integer 1-5. 

* 1 - Debug
* 2 - Info
* 3 - Warning
* 4 - Error
* 5 - Exception

### Temporary File Path

The `temp_file_path` key takes a file path. It is the location the script will save files to temporarily.

### MQTT

The `mqtt` key is a **JSON** object for MQTT Settings with the following keys. 

* `hostname` - MQTT broker's hostname
* `port` - MQTT broker's port
* `username` - MQTT Username
* `password` - MQTT Password
* `topic` - MQTT Topic to listen to
* `ca_certs` - CA certificate Path
* `certfile` - Certificate File Path
* `keyfile` - Certificate Private Key File Path

### Systems
The `systems` key holds a **JSON** object. In that **JSON** object each system is represented by an object whose key is the short_name from Trunk Recorder. This object holds all the settings specific to that system.
