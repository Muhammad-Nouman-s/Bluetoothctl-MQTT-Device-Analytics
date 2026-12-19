# Bluetoothctl MQTT Device Analytics

Notebooks for offline analysis of Bluetooth Low Energy (BLE) scan data. The scans are recorded
with `bluetoothctl` on a gateway, sent over MQTT and exported to CSV. The notebooks clean the raw
logs and turn them into per-device timelines, presence sessions, iBeacon identifiers and
RSSI-based proximity and movement estimates.

Beeta is the name of the MQTT topic/environment used during data collection.

## Notebooks

- `bluetooth_ble_mqtt_device_analytics.ipynb`: the basic pipeline. Loads the MQTT export, parses
  the JSON payloads, cleans the `bluetoothctl` output and extracts MAC addresses, NEW/CHG/DEL
  events, iBeacon tuples and event rates.
- `BLE_Device_Behavior_Tracking.ipynb`: the behaviour analysis. Adds address-scoped iBeacon
  decoding, session-based presence, the reporting behaviour of BlueZ, RSSI proximity classes,
  device-level and rolling motion state, plots and a Tkinter GUI (iBeacon Session Inspector) to
  browse devices and sessions.

The notebooks are published without outputs, so no recorded data or results are stored in this
repository.

## What the analysis does

- Parses the JSON `payload` field of each MQTT message and converts timestamps to UTC.
- Removes ANSI colour codes from the `bluetoothctl` output and normalises MAC addresses.
- Extracts NEW, CHG and DEL device events and rebuilds the event history of each device,
  keeping controller (gateway) events separate.
- Assigns every record only to the address it carries. The hexadecimal lines of a
  `ManufacturerData Value` record are attached to that record and stored before the next record is
  read, and a payload is accepted as an iBeacon frame when it contains the prefix `0x02 0x15`
  followed by at least 21 bytes (UUID, Major, Minor, measured power).
- Takes the analysed beacons from a deployment record (`DEPLOYED_BEACONS`), because a beacon may
  never print its manufacturer data in a `bluetoothctl` log. Without a record, every address with a
  decoded iBeacon frame is analysed.
- Splits each beacon's records (NEW, CHG and DEL) into sessions with the inactivity rule
  t<sub>i</sub> − t<sub>i−1</sub> > Δt<sub>gap</sub> (default 180 s) and computes first seen,
  last seen, number of sessions, total time present and gaps between sessions.
- Reports the reporting behaviour of BlueZ for each beacon: NEW, CHG and DEL counts, logged RSSI
  values, session counts for gaps from 60 to 600 s and at the default gap without DEL records or
  with receptions only, consecutive NEW and DEL records, RSSI values that follow a clearing
  (`RSSI is nil`) or the creation of the device entry, clearings per discovery stop and the longest
  interval without records.
- Assigns each RSSI value a proximity class (NEAR ≥ −50 dBm, FAR ≤ −75 dBm, MID-RANGE otherwise)
  and gives each beacon its most frequent class.
- Estimates whether a beacon is STATIC or MOVING from the scaled median absolute deviation of its
  RSSI (σ<sub>MAD</sub> = 1.4826 · MAD): STATIC if σ<sub>MAD</sub> ≤ 3.0 dB, MOVING if
  σ<sub>MAD</sub> ≥ 4.0 dB, and in between MOVING if the median absolute step between consecutive
  values is at least 3.5 dB. The rule is applied over all values of a beacon (device level, also
  with the standard deviation for comparison) and over a rolling window of 30 values.
- Counts events in time bins and plots RSSI over time, proximity, movement, RSSI PDF/CDF and
  event counts.
- Exports figures (PDF, PNG, JPG) and tables (CSV, XLSX) from the GUI.

## Input data

One row per MQTT message, with these columns:

| Column | Content |
|---|---|
| `timestamp_client` | time recorded by the MQTT client |
| `topic` | MQTT topic |
| `payload` | JSON string with `timestamp` (gateway log time) and `revelations` (raw `bluetoothctl` output) |

The raw data contains real device MAC addresses, so it is not part of this repository. Put your
own export in `data/mqtt_input.csv` (the folder is ignored by git) or change `DEFAULT_CSV` in the
first cell. Set `GATEWAY_MAC` there as well.

## Configuration

All settings are in the first code cell of `BLE_Device_Behavior_Tracking.ipynb`.

| Setting | Default | Meaning |
|---|---|---|
| `DEFAULT_CSV` | `data/mqtt_input.csv` | MQTT CSV export |
| `GATEWAY_MAC` | placeholder | address of the gateway controller |
| `DEPLOYED_BEACONS` | empty | deployment record, address → (Major, Minor) |
| `GAP_SECONDS` | 180 | inactivity gap Δt<sub>gap</sub> in seconds |
| `NEAR_RSSI_THRESHOLD`, `FAR_RSSI_THRESHOLD` | −50, −75 | proximity thresholds in dBm |
| `MAD_SCALE` | 1.4826 | normal consistency factor of the MAD |
| `STATIC_MAD_MAX`, `MOVING_MAD_MIN` | 3.0, 4.0 | motion thresholds for σ<sub>MAD</sub> in dB |
| `MOVING_STEP_MIN` | 3.5 | secondary step criterion in dB |
| `ROLLING_WINDOW` | 30 | RSSI values per rolling window |
| `RUN_GUI` | `True` | open the inspector GUI at the end |

Set `RUN_GUI = False` to run the analysis without a desktop session.

## Setup

```bash
pip install -r requirements.txt
jupyter notebook
```

The GUI needs Tkinter and a desktop session, so it will not open on Google Colab or a headless
server. All analysis cells run without it when `RUN_GUI = False`. On Ubuntu, Tkinter can be installed with `sudo apt install python3-tk`.

## Author

Muhammad Nouman, PhD researcher at the Telematics Lab, Politecnico di Bari.
[Website](https://muhammad-nouman-s.github.io/)

Released under the [MIT License](LICENSE).
