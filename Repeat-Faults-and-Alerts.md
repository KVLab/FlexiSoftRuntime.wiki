# Repeat Faults and Alerts

**FlexiSoftRuntime** can show normal input-fault alerts, repeated-fault alerts, and command-failed alerts.

## Normal input fault

When one or more configured channels enter fault, FlexiSoftRuntime shows an operator message containing the affected channels.

The operator can either:

- confirm the configured command/reset request,
- close the alert without sending a command.

The command request is still subject to the Flexi Soft project logic.

## Repeat-fault detection

Repeat detection is maintained per channel.

Example configuration:

```json
"repeat_fault": {
  "count": 3,
  "window_ms": 30000,
  "ignore_after_command_ms": 1500,
  "text_en": "Check that the guard is fully closed."
}
```

| Field | Meaning |
| --- | --- |
| `count` | Number of repeated returns required for a repeat alert |
| `window_ms` | Active counting time window |
| `ignore_after_command_ms` | Protective period after a command/reset |
| `text_<lang>` | Localized repeat-fault text |

## Why `ignore_after_command_ms` exists

A hardware reset can temporarily change monitored input states.

During the reset pulse, Flexi Soft inputs can briefly appear in a transient state that must not be interpreted as a real repair or as a new independent fault return.

Therefore, during the post-command ignore interval FlexiSoftRuntime does not allow that transient state to incorrectly reset or increment the repeat logic.

After the interval expires, the actual channel state is evaluated again.

## Repeat window timing

The operator waiting time before confirming an alert counts into the active repeat window.

The command duration, pulse time, and configured post-command ignore interval are excluded from the active repeat window.

## Command failed

A command-failed alert is shown when the configured command sequence cannot be completed successfully.

The operator can normally retry or close the alert.

If command failures repeat, check:

- communication state,
- RK512 write block,
- command token,
- output byte/bit mapping,
- Flexi Soft RS-232 routing,
- project-side command/reset logic.

## Reload and reconnect

Reload/reconnect can occur while alert windows exist.

After configuration or communication changes, always verify the current machine state rather than assuming an older alert still represents the latest state.
