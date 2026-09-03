# Safety and Integration

This page defines the most important integration boundary of **FlexiSoftRuntime**.

> **FlexiSoftRuntime is not part of the machine safety function.**

## Required safety boundary

The following must remain inside the safety controller project and machine wiring:

- safety input evaluation,
- safe state generation,
- safety output control,
- reset permissibility,
- enable conditions,
- interlocks,
- prevention of unsafe restart.

FlexiSoftRuntime may only provide monitoring, operator information, and a configured external command/request.

## Command request principle

Typical architecture:

```text
FlexiSoftRuntime
    -> RK512 command bit
    -> Flexi Soft project
    -> project validation
    -> short internal reset/request pulse
    -> safety logic
```

The Flexi Soft project must decide whether the external request is accepted.

## Fail-safe behavior

Loss of:

- Windows,
- FlexiSoftRuntime,
- Ethernet,
- RS-232,
- the converter,
- RK512 communication

must not remove the machine safety function.

An external request should not be able to remain permanently effective merely because the PC or communication fails.

## Hardware/project-side pulse

Even if FlexiSoftRuntime holds a command bit only for a configured time, the Flexi Soft project should generate its own controlled short pulse or equivalent one-shot logic.

This adds an important layer of independence from the PC application.

## Operator use

An operator message can indicate that a monitored Flexi Soft state is in fault.

The operator still has to verify the actual machine condition before requesting reset/recovery.

The application cannot determine every physical cause of a safety fault.

## Integration checklist

Before machine deployment verify:

- channel status bits against the Flexi Soft project,
- command write block and bit,
- RS-232 routing,
- reset permissive logic,
- safe-state independence from the PC,
- behavior during communication loss,
- behavior during PC restart,
- behavior when the physical fault remains present.
