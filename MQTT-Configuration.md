MQTT Connection can be achieved three ways. You can connect with no auth, with basic auth user/pass or with mTLS using CA, Certificate and Private Key.


## Default Configuration Settings

```
{
    "mqtt": {
        "hostname": "mqtt.example.com",
        "port": 1883,
        "username": "",
        "password": "",
        "topic": "trunk_recorder/feeds/audio",
        "ca_certs": "",
        "certfile": "",
        "keyfile": ""
    },
}
```

## Basic Connection
To connect to MQTT the minimum you need will be the `hostname`, `port` and the `topic` to listen to for files. 

## Authentication
Authentication can be configured on the MQTT broker in various ways. It is recommended to configure broker to use either mTLS or User/Pass.

### User Authentication
For user auth, you need to only provide a `username` and `password`.

### mTLS Authentication

To use mTLS you will need to provide the path to your CA certificate `ca_certs`, the Self-Signed Certificate `certfile`, and the certificates private key `keyfile`. 
