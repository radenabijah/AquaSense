# Sensor ingestion contract

The device can submit one water-quality reading as JSON to either
`POST /api/readings` or the compatible `POST /api/water` endpoint.

```json
{
  "deviceId": "pond-device-01",
  "location": "Point A",
  "temperature": 27.5,
  "ph": 7.2,
  "turbidity": 12.0,
  "recordedAt": "2026-10-18T10:00:00.000Z"
}
```

All sensor values must be JSON numbers (not numeric strings):

| Field | Required | Unit / accepted value |
| --- | --- | --- |
| `temperature` | Yes | Degrees Celsius; -50 through 100 |
| `ph` | Yes | pH scale; 0 through 14 |
| `turbidity` | Yes | NTU; finite and non-negative |
| `deviceId` | No, recommended | Non-empty string, at most 100 characters; defaults to `pond-device-01` |
| `location` | No | Non-empty string, at most 100 characters; defaults to `Point A` |
| `recordedAt` | No | Sensor capture time in ISO 8601 with timezone; defaults to server receipt time |

The server sets `receivedAt` on every saved reading. Valid readings captured
more than five minutes before receipt are retained for history with
`isDelayed: true`, but do not create threshold alerts. Timestamps more than 60
seconds in the future are rejected to allow for small device clock differences
without accepting implausible future data. Invalid payloads receive HTTP 400
with a `message` and an `errors` array; valid readings receive HTTP 201 and
include `reading`, `alerts`, and a `validation` summary.

The accepted value limits are data-integrity bounds, not aquaculture safety
thresholds. Safety thresholds are configured separately in AquaSense settings.

## Receiving sensor readings over MQTT

The backend can subscribe to an MQTT broker and process messages through the
same validation, MongoDB storage, and threshold-alert flow as HTTP readings.
Install dependencies from this directory and configure these values in
`server/.env`:

```env
MQTT_URL=mqtt://localhost:1883
MQTT_TOPIC=aquasense/pond-1/readings
```

`MQTT_URL` is required to enable the MQTT subscriber. For a HiveMQ Community
Edition broker running on the same computer as the backend, use
`mqtt://localhost:1883`. If the broker runs on another computer on the local
network, use its local IP address instead, for example
`mqtt://192.168.1.25:1883`. Keep the broker and devices on a trusted network;
the default local broker connection is not encrypted or authenticated.

For HiveMQ Cloud, set `MQTT_URL` to the cluster's secure MQTT host and port
(typically `mqtts://<cluster-host>:8883`) and configure the client credentials
provided in the HiveMQ Cloud console:

```env
MQTT_URL=mqtts://<cluster-host>:8883
MQTT_USERNAME=<mqtt-username>
MQTT_PASSWORD=<mqtt-password>
MQTT_TOPIC=aquasense/pond-1/readings
```

Use the same cluster, topic, credentials, and TLS settings in the hardware's
MQTT client. Keep these credentials private in `.env`; do not commit them or
put them in frontend code.

Start the broker, then start the backend with `npm run dev` or `npm start`.
The backend logs when it connects and subscribes. The hardware should publish
JSON to the configured topic, using the same fields and value types as the
HTTP ingestion contract above. Invalid JSON or sensor data is logged and
rejected; valid readings are saved and become available through the existing
API and frontend.

Example MQTT message for `aquasense/pond-1/readings`:

```json
{
  "deviceId": "pond-device-01",
  "location": "Point A",
  "temperature": 27.5,
  "ph": 7.2,
  "turbidity": 12,
  "recordedAt": "2026-12-03T02:00:00.000Z"
}
```

Set `recordedAt` to the actual sensor capture time. If the timestamp is more
than five minutes before the backend receives the message, the reading is
stored as delayed and does not create threshold alerts.

## Simulating a sensor device

Start the API server, then in another terminal run the simulator from this
directory:

```powershell
npm run simulate -- --scenario all --count 1
```

Available scenarios are:

| Scenario | Behavior |
| --- | --- |
| `normal` | Sends a reading in a typical safe range. |
| `breach` | Sends values above the default temperature, pH, and turbidity alert thresholds. |
| `delayed` | Sends a valid reading captured six minutes before the server receives it. |
| `invalid` | Sends a string instead of a numeric pH value and expects HTTP 400. |
| `disconnect` | Sends no reading and waits, simulating a device going silent. |
| `all` | Runs each of the above scenarios in order. |

The default scenario sends one normal reading to
`http://localhost:5000/api/readings`. Options can override the endpoint, device,
location, number of repetitions, and timing:

```powershell
npm run simulate -- --scenario normal --count 10 --interval-ms 1000 --device-id pond-device-01 --location "Point A"
```

Use `--endpoint` to specify a different full ingestion URL and
`--disconnect-ms` to set the silent period. `all` repeats the scenario sequence
`--count` times. A simulated disconnect only stops sending data; it does not
change device connectivity state in the API.

Run the automated simulator and ingestion-validation tests with:

```powershell
npm test
```

## Device status, alerts, and history

The current frontend is designed for the project's single sensor device and
does not show multi-device selectors or filters. Readings still keep their
`deviceId`, and the API supports device-specific queries so adding more devices
later will not require changing the stored reading format.

`GET /api/devices` returns one latest-reading summary per `deviceId`. Device
status is based on the configured sampling interval: online within two expected
intervals, stale within five, and offline after that. Status is inferred from
the latest received reading, so the device does not need a separate heartbeat
message. Devices appear after their first reading.

`GET /api/water/latest?deviceId=pond-device-01` returns the latest reading for
one device; omitting `deviceId` returns the latest reading across devices.
`GET /api/fish-recommendations?deviceId=pond-device-01` follows the same
selection behavior.

The fish endpoint returns selected species native to the Philippines or
farmed there in freshwater or brackish-water ponds. Each species is compared
against application screening ranges for temperature, pH, and turbidity.
The UI displays only species whose three measured values match; freshwater
matches are marked `Recommended` and brackish-water matches are marked
`Confirm Salinity` because the system does not measure salinity. These are
preliminary matches, not a guarantee of successful culture; pond type,
dissolved oxygen, and local BFAR guidance also matter. Native does not mean
endemic, and this curated list is not exhaustive. The [FAO Cultured Aquatic
Species Information Programme](https://www.fao.org/fishery/culturedspecies/en)
is a global reference.

Fish species are stored in the `fishspecies` MongoDB collection. Seed or
update the curated catalogue from the server directory with:

```powershell
npm run seed:fish
```

The endpoint returns the species list even without readings, with
`water: null` and `Waiting for reading` statuses.

Reading history endpoints return a paginated object rather than a bare array:
`GET /api/water/history?page=1&limit=25&deviceId=pond-device-01&date=2026-11-16`.
`page` starts at 1, `limit` defaults to 20 and is capped at 100, and `date`
filters by UTC calendar day. The response includes `items`, page totals, and
average sensor values for the complete filtered result set.

Threshold alerts are scoped to a device and sensor type. An unsafe reading
creates one active alert for that condition; repeated unsafe readings update
that alert rather than creating duplicates. Acknowledging an alert records
`acknowledgedAt`. When a later, non-delayed reading returns to the configured
safe range, the alert is automatically resolved with a reason and timestamp.
Operators can also manually resolve an alert through
`PATCH /api/alerts/:id/status` with `{"status":"acknowledged"}` or
`{"status":"resolved"}`.
