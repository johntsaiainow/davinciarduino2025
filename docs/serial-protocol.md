# Serial protocol

Use USB CDC or the controller's `Serial2` UART at 115200 baud. Send one JSON object per line with a `command` string and, for commands that need arguments, a `data` object.

```json
{"command":"get_status"}
{"command":"get_energy_policy"}
{"command":"set_energy_enabled","data":{"value":false}}
```

The last example changes the machine's Energy Agent state. Use `get_energy_policy` to check the current state before changing it. Enabling the agent through `set_energy_enabled` also turns off business mode if it is active.

| Request | Purpose |
| --- | --- |
| `get_status` | Read machine status, including the Energy Agent snapshot. |
| `get_temp` | Read current temperature data. |
| `get_energy_policy` | Read the enabled flag, thresholds, temperature policy fields, and business-hours window. |
| `set_energy_policy` | Update only the supplied policy fields. The time-window endpoints use minutes since midnight. |
| `set_energy_enabled` | Set the enabled state from `data.value`. |

## Receiving data

- Command responses include `status` and `command`, with `message` and `data` when provided. Check the status and match the command before using its data. An invalid request can return an error identifier in the command field.
- The Energy Agent sends a standalone JSON object with an `energy` key when the firmware clock enters a new minute. Machine events also arrive as timestamped plain-text lines. Process these independently of command responses.
- Responses and Energy Agent telemetry are emitted on both interfaces. Keep requests in sequence when collecting replies from a shared controller.

The desktop GUI uses the legacy line command `getmachinestatus`. For terminal and desktop setup, see the [service tool instructions](../README.md#service-tools-and-iot-integration).

Firmware references: [command dispatch](../src/main.cpp), [JSON handlers](../src/JsonCommandHandler.cpp), and [response framing](../src/JsonUtil.cpp).
