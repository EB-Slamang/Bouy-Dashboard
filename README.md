# Antarctic Buoy Array — Mission Dashboard

A real-time web dashboard for monitoring a network of Antarctic wave-measuring buoys. Built for EEE4113F as a communications subsystem demonstration. Telemetry is received over Iridium SBD (satellite) or via HC-05 Bluetooth serial from a local Itsy Bitsy-based buoy node, then displayed on an interactive map with wave analysis plots and a full command interface.

A simulation mode is included so the dashboard can be run and demonstrated without any hardware.

---

## What it does

**Fleet view** — Live map showing every registered buoy's position, operating mode, GPS fix status, significant wave height (Hs), and LoRa RSSI. Markers update in real time as telemetry arrives. Drift paths can be toggled on to show each buoy's track over the last 500 records.

**Detail panel** — Per-buoy breakdown including wave height, coordinates, last-seen time, and a rendered Power Spectral Density (PSD) plot drawn from the onboard FFT summary. The plot updates automatically whenever a new `sd_summary` packet arrives.

**History tab** — Scrollable drift log showing the last 20 position records with Hs and RSSI columns, total drift distance computed via the Haversine formula, and a CSV export button.

**Command tab** — Queue Iridium mobile-terminated (MT) commands to change a buoy's operating mode (Calibration / Active Sensing / Low Power). Commands are persisted in the database and sent on the next satellite window.

**HC-05 tab** — Direct serial interface to a locally connected buoy over Bluetooth. Supports live IMU streaming, SD card data retrieval, LoRa link testing, and mode changes. All incoming serial lines appear in a scrollable log.

**Iridium webhook** — REST endpoint (`POST /api/webhook/iridium`) accepts binary SBD payloads forwarded from the RockBLOCK DirectIP service and unpacks them automatically.

---

## Requirements

- Python 3.8 or newer
- Windows (the provided `launch.bat` handles everything else)

The batch file installs all Python dependencies automatically on first run:
```
flask  flask-socketio  flask-sqlalchemy  flask-cors  pyserial
```

---

## Quick start

1. **Download or clone** this repository so all files are in the same folder:
   ```
   app.py
   Buoy_Dashboard_v6.html
   launch.bat
   ```

2. **Double-click `launch.bat`**. It will:
   - Check that Python is installed
   - Install dependencies silently
   - Start the Flask server on `http://127.0.0.1:5000`
   - Open the dashboard in your browser after 5 seconds

3. **Keep the terminal window open** while using the dashboard. Closing it shuts the server down.

> The dashboard runs entirely on your local machine — no internet connection is required after dependencies are installed.

---

## Configuration

Open `app.py` and edit the block at the very top of the file:

```python
# ==========================================
# USER CONFIGURATION — edit these as needed
# ==========================================

SIMULATION_MODE = True    # True  → no hardware needed; generates synthetic telemetry
                           # False → reads live data from the HC-05 on COM_PORT

SIM_NODE_ID = "01"        # Node ID used by the simulated buoy (e.g. "01", "02")
                           # Must match a registered buoy in the dashboard.

COM_PORT  = "COM10"       # Serial port of your HC-05 Bluetooth adapter.
                           # Check Device Manager (Windows) or /dev/tty.* (Mac/Linux).
BAUD_RATE = 9600          # Must match the baud rate configured on the HC-05 module.
```

| Setting | What to change |
|---|---|
| `SIMULATION_MODE` | Set to `False` when the HC-05 hardware is connected |
| `SIM_NODE_ID` | Change to whichever buoy ID you want the simulated data attributed to |
| `COM_PORT` | Set to your HC-05's COM port (find it in Windows Device Manager → Ports) |
| `BAUD_RATE` | Only change if you have re-programmed the HC-05 AT settings |

After editing, save the file and re-run `launch.bat`.

---

## Simulation mode

When `SIMULATION_MODE = True`, the server generates a synthetic buoy at the position set in `serial_thread()` (default: −62.48°S, −58.30°W near King George Island). Every 5 seconds it emits a `status` packet with random position drift and Southern Ocean sea-state values (Hs ≈ 2.1–3.4 m, Tz ≈ 7.2–9.5 s). Every 15 seconds it also emits an `sd_summary` packet containing a 20-point PSD array, which triggers the spectrum plot in the Detail tab.

To test with a different buoy, change `SIM_NODE_ID` to the desired node ID and ensure that buoy is registered in the dashboard (use the **+ Add Buoy** button in the top bar, or the buoy will be auto-registered when the first packet arrives).

---

## Hardware mode

1. Set `SIMULATION_MODE = False` and `COM_PORT` to the correct port.
2. Pair the HC-05 module in Windows Bluetooth settings.
3. Run `launch.bat`. The bridge will automatically reconnect if the serial connection drops.

The HC-05 tab in the dashboard provides direct serial control: send `STATUS`, `GET_SD`, `GET_LIVE`, `STOP`, `LORA_TEST`, and `SET_MODE:<n>` commands. Responses are parsed and displayed in the appropriate panel.

---

## REST API

The Flask server exposes the following endpoints, which the dashboard calls internally:

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/buoys` | Fleet status — latest telemetry record per buoy |
| `GET` | `/api/history` | Full telemetry history (up to 500 records per buoy) |
| `POST` | `/api/buoys/add` | Register a new buoy node |
| `POST` | `/api/telemetry/add` | Manually ingest a telemetry record |
| `POST` | `/api/command` | Queue an Iridium MT mode-change command |
| `GET` | `/api/commands/pending` | List unsent queued commands |
| `POST` | `/api/webhook/iridium` | Iridium SBD DirectIP webhook receiver |
| `GET` | `/api/status` | Server health check |

---

## Project structure

```
├── app.py                   # Flask server, serial bridge, database models, REST API
├── Buoy_Dashboard_v6.html   # Single-file frontend (Leaflet map, Socket.IO, Canvas PSD)
├── launch.bat               # One-click startup script for Windows
└── buoy_data.db             # SQLite database (auto-created on first run)
```
