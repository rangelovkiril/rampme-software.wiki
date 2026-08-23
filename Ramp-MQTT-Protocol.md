# Ramp MQTT Protocol

**English** · [Български](Ramp-MQTT-Protocol-BG)

This is the contract between the backend and the ramp firmware. It is the only interface between them: the backend never talks to hardware any other way, and the firmware never calls the HTTP API. The authoritative source is `backend/src/services/ramp/bridge.ts`; this page mirrors it for the hardware team.

## Topics

Two topics per vehicle, keyed by `vehicle_id`. No information is duplicated into the topic string beyond the vehicle id; everything else is in the payload.

`ramp/{vehicle_id}/cmd` carries commands from backend to hardware, QoS 1:

```json
{ "action": "new_reservation",    "id": 123 }
{ "action": "cancel_reservation", "id": 123 }
{ "action": "deploy" }
```

`ramp/{vehicle_id}/state` carries state from hardware to backend, QoS 1, retained:

```json
{ "state": "idle" | "deploying" | "deployed" | "retracting" | "done" | "error",
  "reason": "optional string" }
```

> [!NOTE]
> The state topic is retained so that when the backend restarts it immediately learns each ramp's last known state without waiting for the next transition. The command topic is not retained.

## Lifecycle

1. A rider creates a reservation. The backend publishes `new_reservation` with the reservation id.
2. If the rider cancels, the backend publishes `cancel_reservation` with the same id.
3. When proximity detection sees the vehicle arrive at a stop that has pending reservations, the backend publishes `deploy`.
4. The hardware publishes its state transitions. When it reports `done`, the backend marks the matching reservations done.
5. If the hardware does not report `deploying` within `DEPLOY_TIMEOUT_MS` (default 20000) after a `deploy` command, the backend expires those reservations.

> [!IMPORTANT]
> Everything after the `deploy` command is the hardware's responsibility. The backend triggers the deploy and then only listens; it does not drive the physical motion. The firmware owns the mechanical sequence and reports honest state, including `error` with a `reason` when it cannot complete.

## Payload validation

Incoming `state` payloads are untrusted hardware input, so the backend validates them against a TypeBox schema (`HardwareStateSchema`) before acting. A malformed or unexpected payload is rejected rather than allowed to move a reservation. Firmware must send exactly the shape above; extra or missing fields will fail validation.

## Broker

Production uses HiveMQ Cloud on its free tier. The backend connects only when `MQTT_URL` is set, along with `MQTT_USERNAME` and `MQTT_PASSWORD`; with no `MQTT_URL` the entire MQTT and ramp-hardware integration is skipped and the backend runs normally without it.

The isolated stage backend (`backend-stage` in `fleet`) points `MQTT_URL` at `hw-sim` instead, an in-process broker that accepts unauthenticated connections, so no MQTT credentials are provisioned for it at all.

## Testing without hardware

[`hw-sim`](https://github.com/rangelovkiril/rampme-software/tree/main/hw-sim) is the executable reference implementation of this page: an in-process MQTT broker plus a per-vehicle hardware state machine that speaks exactly the protocol above, so the reservation lifecycle, including timeout and error paths, can be exercised without physical hardware or a second managed broker. It backs `backend-stage`, reachable at `api-stage.rampme.site`.

Each vehicle has its own active response profile, switchable at runtime over HTTP without restarting the process: `POST /vehicles/{vehicleId}/profile`, body `{ "profile": "happy" | "no-ack" | "error" }`.

| Profile | Behavior on `deploy` |
|---|---|
| `happy` (default) | Publishes `deploying`, then `deployed`, then `done` |
| `no-ack` | Publishes nothing, exercises the caller's own deploy-acknowledgement timeout |
| `error` | Publishes a single `error` state instead of the happy-path sequence |

See `hw-sim/AGENTS.md` in the repo for its full structure and environment variables. `hw-sim` is a testing counterpart, not a certification suite for the firmware; this page remains the cross-repo contract either side must honor.
