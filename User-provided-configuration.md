**NOTE: This wiki page will be removed after `1.4.0` release.**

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
The contents of the config file will be validated against a [JSON-Schema](https://github.com/aeternity/epoch/blob/v1.2.0/apps/aeutils/priv/epoch_config_schema.json). If any parameters violate the schema, the node will fail to start.

### Configuration Examples
- [Full reference](https://github.com/aeternity/epoch/blob/v1.2.0/apps/aeutils/test/data/epoch_full.yaml)
- [Minimal testnet config](https://github.com/aeternity/epoch/blob/v1.2.0/apps/aeutils/test/data/epoch_testnet.yaml)