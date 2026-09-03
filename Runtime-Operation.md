# Runtime Operation

**FlexiSoftRuntime** normally runs in the Windows notification area.

The tray icon provides a compact view of communication and monitored channel state.

## Tray icon

Typical states:

| State | Meaning |
| --- | --- |
| Green | Communication is active and no configured monitored channel is in fault |
| Grey | Communication is inactive or transport is disconnected |
| Yellow / reconnect indication | Connection opening or reconnect is in progress |
| Red | Communication is active and at least one configured channel is in fault |

The exact displayed text is localized through `conf\languages.json`.

## Tray menu

The tray menu contains:

- application title
- status of configured channels
- manual command entries for enabled channels
- Reload config
- Reconnect
- Language
- About
- Exit

Channel status rows are informational.

Manual command items queue the configured command for the selected channel.

## Reload config

**Reload config** reloads machine configuration and translations without requiring a full application restart.

Reload is intended for service/configuration changes. Always verify the resulting state after changing communication or channel mapping.

## Reconnect

**Reconnect** closes and reopens the active communication transport.

It is useful after:

- reconnecting an Ethernet/RS-232 converter,
- changing serial or network configuration,
- recovering from a transport fault.

## About

The About window shows metadata compiled into the executable, including the current version and build date.

It also provides buttons for local documentation and the log.

## Language

The selected runtime language is stored in `conf\runtime_state.json`.

This does not modify the default language in `conf\config.json`.

## Exit

Exit closes active UI windows, stops the runtime communication thread, and terminates the application.

If the application is used continuously on a machine OP/PC, normal shutdown is preferable to killing the process.
