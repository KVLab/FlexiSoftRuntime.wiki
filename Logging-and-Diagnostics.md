# Logging and Diagnostics

**FlexiSoftRuntime** writes a service log that is intended for communication and runtime diagnostics.

## Logging configuration

Typical configuration:

```json
"logging": {
  "enabled": true,
  "file": "flexi_runtime.log",
  "newest_first": true,
  "max_bytes": 65536
}
```

Important fields:

| Field | Meaning |
| --- | --- |
| `enabled` | Enables or disables logging |
| `file` | Log path |
| `newest_first` | Writes newest records at the top when enabled |
| `max_bytes` | Approximate rotation/size limit |

Recommended production mode:

```json
"newest_first": true
```

The log text is always in English, regardless of the UI language.

## Log flood protection

Repeated communication faults can otherwise create very noisy logs.

FlexiSoftRuntime limits repetitive logging and distinguishes transport state from CPU/communication state where possible.

## Opening the log

The About window contains a button to open the application log.

If the configured log file cannot be opened, verify:

- file path,
- write permissions,
- parent directory existence,
- configuration syntax.

## Useful diagnostic sequence

When the Runtime is not ready:

1. check tray state;
2. open the log;
3. identify whether the problem is transport opening, timeout, RK512 reply, or channel state;
4. check converter/COM settings;
5. use **Reconnect**;
6. verify Flexi Soft routing and project status.

## Common categories

### Transport not connected

Check:

- COM port existence,
- TCP host/port,
- Ethernet/RS-232 converter,
- cable/wiring.

### Transport connected but CPU/RK512 not ready

Check:

- baud/serial settings,
- RK512 local/reply values,
- read block,
- Flexi Soft RS-232 routing.

### Command rejected or failed

Check:

- write block,
- token,
- command byte/bit,
- project-side enable/reset logic,
- current communication state.

### Runtime state write warning

A failure to save `runtime_state.json` is not a machine safety event.

It means the last user choice may not persist across restart.

Check directory write permissions.
