# Troubleshooting

This page lists common **FlexiSoftRuntime** problems and the first checks to perform.

## Tray stays grey / communication inactive

Check:

1. selected transport in `conf\config.json`;
2. COM port or TCP host/port;
3. Ethernet/RS-232 converter power and configuration;
4. serial line wiring;
5. baud/data/parity/stop-bit settings;
6. application log.

Use **Reconnect** after correcting the problem.

## Network connection opens but RK512 is not ready

Check:

- `rk512.device_local`,
- `rk512.device_reply`,
- polling read block/size,
- RS-232 routing in the Flexi Soft project,
- converter transparency/settings,
- response timeouts.

## Channel always shows fault

Verify:

- `status_byte`,
- `ok_bit`,
- actual Flexi Soft project signal,
- read block mapping.

Do not swap the informational `on_bit` with the `ok_bit`.

## Manual command does nothing

Check:

- communication is fully ready,
- output block/byte/bit,
- RK512 token,
- project-side RS-232 routing,
- project-side command validation,
- reset pulse logic.

## Fault immediately returns after reset

This can be a real machine condition or a channel/simultaneity issue.

Check the physical guard/sensor first.

If the state only appears transiently during reset, review:

```text
repeat_fault.ignore_after_command_ms
```

Do not use an excessively long ignore time to hide a real persistent fault.

## Repeat alert triggers unexpectedly

Review:

```text
repeat_fault.count
repeat_fault.window_ms
repeat_fault.ignore_after_command_ms
```

Remember:

- operator waiting time is part of the repeat window;
- command/pulse/ignore time is paused/excluded from the active window;
- repeat state is tracked per channel.

## README/MANUAL does not open

Preferred viewer:

```text
FlexiSoftMdReader.exe
```

If it is missing, FlexiSoftRuntime tries Notepad and then Windows file association.

Check:

- Reader exists beside `FlexiSoftRuntime.exe`,
- `docs\` files exist,
- selected localized document exists,
- fallback base `README.md` / `MANUAL.md` exists.

## Unicode text is displayed incorrectly

Check:

- JSON files are valid UTF-8,
- the selected language has a suitable `font_face` or `font_file`,
- bundled font file exists,
- `conf\languages.json` is valid.

## Language does not persist

Check write permission for:

```text
conf\runtime_state.json
```

The current session can continue with the selected language even if persistence fails, but the choice may be lost after restart.

## Application will not start on Windows XP

Use the official Release build.

Check that:

- the executable is the Win32/x86 `v141_xp` Release build,
- files were not replaced with a Debug build,
- the release package was extracted completely.

The current public Release was smoke-tested on Windows XP SP3.
