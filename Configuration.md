# Configuration

**FlexiSoftRuntime** uses JSON configuration files.

The primary files are:

```text
conf\config.json
conf\languages.json
conf\runtime_state.json
```

## `conf\config.json`

This is the main machine-specific configuration.

Typical top-level structure:

```json
{
  "language": "en",
  "transport": "network",
  "serial": {},
  "network": {},
  "rk512": {},
  "poll": {},
  "inputs": [],
  "ui": {},
  "logging": {},
  "debug": {}
}
```

Main groups:

| Section | Purpose |
| --- | --- |
| `language` | Default language |
| `transport` | Selects serial or network transport |
| `serial` | COM/RS-232 settings |
| `network` | TCP/UDP settings |
| `rk512` | RK512 addresses and command token |
| `poll` | Polling interval and read block |
| `inputs` | Up to four monitored channels |
| `ui` | UI text such as tray tooltip |
| `logging` | Log output and rotation |
| `debug` | Diagnostic/test options |

## `conf\languages.json`

Contains UI translations and optional font configuration.

Supported language codes in the current package include:

```text
en
cz
uk
fr
de
```

English is the base fallback.

## `conf\runtime_state.json`

This file stores the last runtime choices made by the user, currently mainly the selected language.

Example:

```json
{
  "language": "cz"
}
```

Important behavior:

- if the file is missing, the default from `config.json` is used;
- if it is damaged, a warning is logged and the default configuration is used;
- changing language at runtime does not overwrite `config.json`;
- a write failure is logged but should not immediately revert the current UI language.

## Encoding

UTF-8 is the recommended format.

The JSON parser also supports `\uXXXX` escapes, including surrogate-pair handling, but direct UTF-8 text is preferred for normal configuration and translations.

## Editing configuration

Recommended workflow:

1. stop or temporarily disconnect FlexiSoftRuntime if changing communication mapping;
2. make a backup of the JSON file;
3. edit the file with a UTF-8 capable text editor;
4. validate JSON syntax;
5. use **Reload config** or restart the application;
6. verify tray state and logs.

Incorrect channel bit mapping or command output mapping can produce misleading diagnostics or ineffective commands, so machine-specific configuration must be reviewed carefully.
