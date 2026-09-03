# Communication and RK512

**FlexiSoftRuntime** communicates with a SICK Flexi Soft system through RK512.

The transport can be either direct RS-232 or network transport through a suitable Ethernet/RS-232 converter.

## Communication flow

Typical network installation:

```text
FlexiSoftRuntime
    -> machine Ethernet
    -> Ethernet/RS-232 converter
    -> RS-232
    -> Flexi Soft CPU
```

Direct serial installation:

```text
FlexiSoftRuntime
    -> COM port / RS-232
    -> Flexi Soft CPU
```

## Serial transport

Typical configuration:

```json
"transport": "serial",
"serial": {
  "port": "COM5",
  "baud": 115200,
  "data_bits": 8,
  "parity": "N",
  "stop_bits": 1,
  "timeout_ms": 2500
}
```

The verified project communication normally uses:

```text
115200 8N1
```

The actual COM port and timeout depend on the installation.

## Network transport

Typical configuration:

```json
"transport": "network",
"network": {
  "mode": "tcp_client",
  "host": "192.168.0.7",
  "port": 4001,
  "bind_host": "0.0.0.0",
  "bind_port": 0,
  "connect_timeout_ms": 3000,
  "timeout_ms": 1500
}
```

Supported modes include:

- `tcp_client`
- `udp`

TCP client mode is the normal choice when using an Ethernet/RS-232 converter.

## RK512 settings

Example:

```json
"rk512": {
  "device_local": "0x4F",
  "device_reply": "0x4D",
  "token_hex": "0F 0F 46 4C 58 54 30 31"
}
```

These values are protocol/project settings, not user authentication credentials.

They must match the verified Flexi Soft communication setup.

## Polling

FlexiSoftRuntime periodically reads a configured RK512 block and evaluates channel states from the returned bytes.

The polling configuration defines at least:

- poll period,
- read block,
- read size.

Each monitored channel then maps:

- a status byte,
- an informational ON bit,
- an OK/fault bit.

## Reconnect behavior

If communication drops, FlexiSoftRuntime can reopen the configured transport.

Use the tray **Reconnect** command when you need to force a fresh connection after service work or configuration changes.

## Diagnostics

When communication does not become ready, check in this order:

1. physical RS-232 / converter wiring,
2. converter IP/port,
3. selected transport mode,
4. serial parameters,
5. RK512 local/reply settings,
6. configured read block and size,
7. Flexi Soft project RS-232 routing,
8. application log.
