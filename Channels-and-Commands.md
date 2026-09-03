# Channels and Commands

**FlexiSoftRuntime** supports up to four configured monitored channels.

Each channel maps status information from the RK512 read block and can optionally define a command output.

## Channel configuration

A channel entry typically contains:

```json
{
  "enabled": true,
  "name": "Left side enclosure",
  "status_byte": 0,
  "on_bit": 0,
  "ok_bit": 1,
  "alert_text_en": "Check that the left side of the enclosure is fully closed.",
  "output": {
    "block": "0x42",
    "byte": 0,
    "bit": 0,
    "pulse_ms": 1000
  }
}
```

Important fields:

| Field | Meaning |
| --- | --- |
| `enabled` | Enables monitoring of this channel |
| `name` | Human-readable channel name |
| `status_byte` | Byte index in the polled RK512 status data |
| `on_bit` | Informational ON/OFF state |
| `ok_bit` | Main OK/fault state used by FlexiSoftRuntime |
| `alert_text_<lang>` | Localized operator message |
| `output` | Optional command output definition |

## ON and OK are different

`on_bit` is informational.

`ok_bit` is used to decide whether the monitored channel is in fault.

Do not assume that ON automatically means OK.

The exact meaning depends on the Flexi Soft project.

## Output command

Example:

```json
"output": {
  "block": "0x42",
  "byte": 0,
  "bit": 0,
  "pulse_ms": 1000
}
```

The Runtime:

1. writes the configured command bit,
2. holds it for the configured pulse time,
3. clears it again.

## Flexi Soft project side

The external command must not directly replace the machine safety logic.

The Flexi Soft project should:

- validate whether a reset/enable request is allowed,
- create the required short reset pulse,
- maintain the safe state independently of FlexiSoftRuntime.

A failure or crash of FlexiSoftRuntime must never create or maintain an unsafe state.

## Manual commands

Manual command menu items are intended for controlled service/operator use.

The application does not allow normal manual command execution unless communication and CPU status are usable.

## Machine-specific mapping

Channel bytes/bits and output bytes/bits are project-specific.

Always verify the mapping against the actual Flexi Soft project before deployment.
