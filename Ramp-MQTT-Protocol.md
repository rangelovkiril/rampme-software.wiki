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

The broker is HiveMQ Cloud on its free tier. The backend connects only when `MQTT_URL` is set, along with `MQTT_USERNAME` and `MQTT_PASSWORD`; with no `MQTT_URL` the entire MQTT and ramp-hardware integration is skipped and the backend runs normally without it.

> [!WARNING]
> The broker is not connected in production right now. The `MQTT_URL` secret still holds a placeholder, so the hardware path is inert end to end. Because mocking a broker realistically is hard, the staging backend currently serves only as a gate in front of production rather than as a full hardware test bed.

## Testing without hardware

Set `MOCK_RAMP=true` to have the backend simulate hardware responses, so the reservation lifecycle can be exercised without a physical ramp or a live broker. This is the intended way for firmware and backend work to proceed in parallel until a broker and real hardware are wired up.
