## User-provided configuration

The `epoch` system supports user-provided parameters via a JSON- or YAML-formatted config file.

### File name and location
The format of the config file is determined from the file extension: `.json` for JSON, or `.yaml` for YAML.

The location of the file can be specified in a few different ways, in order of priority:
1. The OS environment variable `EPOCH_CONFIG` contains a filename
2. The Erlang/OTP environment variable `-aecore config` contains a filename
3. A file named `epoch.{yaml,json}` exists in `${HOME}/.epoch/${sname}/`
4. A file named `epoch.{yaml,json}` exists in `${EPOCH_TOP}/`

If all above checks fail, no user configuration is applied.

`${sname}` represents the name part of the Erlang node name (the part before `'@'`).

### Validation
The contents of the config file will be validated against a [JSON-Schema](https://github.com/aeternity/epoch/blob/master/apps/aeutils/priv/epoch_config_schema.json). If any parameters violate the schema, the node will fail to start.

### Currently supported parameters
```
peers:
    description:
        Pre-configured addresses of epoch nodes to contact
    type: array
    items:
        type: string
        example: "http://a.b.c:123/"
keys:
    type: object
    properties:
        dir:
            description:
                Location (directory) of the public/private key pair
            type: string
        password:
            description:
                Password used to encrypt the key-pair files
            type: string
chain:
    type: object
    properties:
        persist:
            description:
                If true, all changes to the chain are written to disk.
            type: boolean
        db_path:
            description:
                The directory where the chain is persisted to disk.
            type: string
mining:
    type: object
    properties:
        autostart:
            description:
                If true, the node will start mining automatically.
            type: boolean
logging:
    type: object
    properties:
        hwm:
            description:
                Controls the overload protection in the logs. Default=50.
            type: integer
            minimum: 50
        console:
            description:
                Sets the log level in the Erlang shell. Default=none.
            type: string
            enum:
                - debug
                - info
                - notice
                - warning
                - error
                - critical
                - alert
                - emergency
```