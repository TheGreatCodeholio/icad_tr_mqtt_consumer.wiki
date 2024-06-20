## Log Level Settings

The `log_level` configuration takes an integer between 1-5. The default is 1 which is loud and obnoxious. The log is located in the `log/` folder from the scripts root folder. It is rotated at midnight and kept for 7 days before being rolled.

## Configuration Key

This key is at the global level in the main configuration.

```
{
    "log_level": 0
}
```

### Log Level Configuration
- **log_level**: 
  - *Type*: `int`
  - *Default*: `1`
  - *Description*: Sets the verbosity level of the logs. The available levels are:
    - `1`: Debug
    - `2`: Info
    - `3`: Warning
    - `4`: Error
    - `5`: Exception

## Log Levels

- **1 - Debug**: 
  - The most verbose level. Used for debugging and includes detailed information about the application's execution.

- **2 - Info**: 
  - Provides informational messages that highlight the progress of the application at a coarse-grained level.

- **3 - Warning**: 
  - Indicates potentially harmful situations that do not stop the execution of the application.

- **4 - Error**: 
  - Indicates error events that might still allow the application to continue running.

- **5 - Exception**: 
  - Captures critical issues that typically require immediate attention and may cause the application to terminate.

## Log Management

- **Location**: 
  - The log file is located in the `log/` folder from the script's root directory.

- **Rotation**: 
  - The log file is rotated at midnight.

- **Retention**: 
  - Logs are kept for 7 days before being rolled and deleted.