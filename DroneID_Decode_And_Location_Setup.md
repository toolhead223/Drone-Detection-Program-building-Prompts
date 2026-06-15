# Filling the Empty Fields & Locating Drones — Setup Guide

This explains how to fill the **Serial / Drone pos / Operator pos / Alt / Speed**
fields that show as `—` on the scanner cards, and every drone-location method
available with your hardware (2× ADALM-Pluto, RTL-SDR V4, HackRF One, Alfa Wi-Fi).

---

## 1. Why the fields are empty

The cards you see come from the **UPL1-B energy sweep**: the HackRF/Pluto detects
RF energy in the 2.4/5.8 GHz bands and the signature classifies it as *DJI OcuSync*.
That is **detection, not decode** — it tells you a DJI link is present and roughly
how strong it is (RSSI → range ring), but it does not read the drone's telemetry.

The Serial, drone GPS, operator GPS, altitude and speed live inside the
**DJI DroneID beacon**, which is broadcast **unencrypted** (DJI's equivalent of
FAA Remote ID). It *can* be decoded. The OcuSync **video/control** link is
AES-encrypted and cannot be decoded — but you don't need it; DroneID carries the
telemetry.

### The decode pipeline (what already exists vs. the one missing stage)

| Stage | File / endpoint | Status |
|------|------------------|--------|
| Capture IQ burst (Pluto) | `droneid_decode_bridge.py` | ✅ |
| **IQ → decoded DroneID frame/JSON** | `WHISPERCATCH_DJI_DECODER_CMD` external JSON-lines decoder | ✅ configured via DroneSecurity wrapper; RF/hardware still must be validated |
| Turbo / rate-match decode | `remove_turbo.exe` (`scripts/build_turbofec_windows.ps1`) | ✅ |
| Frame → serial/GPS/operator/home | `/api/v1/cuas/dji-decoder/deframe` | ✅ |
| **Decoded record → cards + map** | `/api/v1/cuas/dji-decoder/ingest` | ✅ (new) |

The app now supports two real passive decoder paths:

- `WHISPERCATCH_DJI_DECODER_CMD=python scripts\dronesecurity_dji_live_jsonl.py --source auto --sample-rate 20000000 --duration 0.8`
- `gr-droneid` GNU Radio OOT source under `.wcs_deps` for operators who want to build/install the GNU Radio block into the active GNU Radio runtime.

The DroneSecurity wrapper is the configured path on this Windows workstation. It
uses HackRF/Pluto captures and emits one JSON object per CRC-valid decoded DJI
DroneID frame. It does not replay samples unless explicitly run with
`scripts\dronesecurity_dji_jsonl.py --input-file ...`.

---

## 2. Recommended: decode DroneID with `gr-droneid`

`gr-droneid` is the GNU Radio Out-Of-Tree module named in your master list.
Use `gr-droneid-update-3.10` for GNU Radio 3.10, or `gr-droneid-update` for
PothosSDR's GNU Radio 3.9 runtime on this Windows machine.

**Steps**

1. Install GNU Radio 3.10 + `gr-droneid-update-3.10` (Linux or WSL2 is the path of
   least resistance; PothosSDR on Windows can host the Pluto via `ip:192.168.2.11`).
   On this Windows repo, fetch/build the recommended source branch with:

   ```powershell
   .\scripts\setup_gr_droneid_windows.ps1 -SkipBuild
   ```

   The app reports this state through `GET /api/v1/sdr/toolchain` and
   `GET /api/v1/cuas/dji-decoder/status`. Source-present is not the same as
   installed; the GNU Radio block must be built into the active runtime.
2. Run its decoder against your Pluto so it prints **one JSON object per line** to
   stdout, e.g. `{"serial":"...","drone_lat":...,"drone_lon":...,"operator_lat":...,"altitude_m":...}`.
   Field aliases (`latitude`/`lat`, `operator_lat`/`pilot_lat`, etc.) are handled
   automatically by `dji_decoder.normalize_decoder_record`.
3. Pipe that into the ingest bridge — it forwards each record to the backend,
   which normalizes, plots the exact drone + operator GPS, and fills every card field:

   ```bash
   python my_gr_droneid_decoder.py | python droneid_jsonl_ingest.py --base http://127.0.0.1:8765
   # or let the bridge launch the decoder:
   python droneid_jsonl_ingest.py --cmd "python my_gr_droneid_decoder.py --pluto ip:192.168.2.11"
   ```

**Prove the wiring without a decoder or drone:**

```bash
python droneid_jsonl_ingest.py --self-test
```

This ingests one synthetic record; the scanner card then shows a serial, drone
GPS, operator GPS and altitude — confirming the whole path from decoder → map is
live. (You can also `--file decoded_samples.jsonl` to replay a capture.)

> Alternative to the bridge: set `WHISPERCATCH_DJI_DECODER_CMD` to a JSON-lines
> decoder command and the watch workflow consumes it directly. Either path ends at
> `/api/v1/cuas/dji-decoder/ingest`. The legacy `droneid_decode_bridge.py`
> no longer emits dummy zero-bit decodes; it requires a real decoder command.

**Why this is also the best location answer:** a decoded DroneID frame contains
the drone's own GPS *and* the operator's GPS. Plotting those needs no geometry and
is far more accurate than any RF estimate.

---

## 3. Locating drones that *don't* broadcast decodable DroneID

When you can't decode (weak signal, non-DJI, encrypted), fall back to RF geometry.
Accuracy honesty matters: the map shows an **uncertainty circle**, never a fake dot.

### A. One location, omni antenna — range ring only
A single co-located receiver can only say "stronger/weaker" → an RSSI **range
ring** (already shown). It cannot produce a point. `GET /api/v1/cuas/geolocate/rssi-range`
previews the RSSI→range conversion.

### B. One location, directional antenna — bearing cone
Point a directional antenna (patch/Yagi), rotate for peak RSSI, and submit the
heading. One bearing = a **direction cone**, not a point:

```
POST /api/v1/cuas/geolocate/bearings
{ "drone_key":"DJI-1", "bearings":[ {"sensor_lat":..,"sensor_lon":..,"bearing_deg":210} ] }
```

### C. Two+ separated bearings — intersection point
Take bearings from **two separated spots** (or two directional antennas); the
backend least-squares-crosses them into a point + uncertainty:

```
POST /api/v1/cuas/geolocate/bearings
{ "drone_key":"DJI-1", "bearings":[
    {"sensor_lat":42.295,"sensor_lon":-83.005,"bearing_deg":45},
    {"sensor_lat":42.295,"sensor_lon":-82.995,"bearing_deg":315} ] }
```

### D. Multiple separated receivers — RSSI multilateration
Place receivers **50–200 m apart**, measure the same drone's RSSI on each, and
fuse:

```
POST /api/v1/cuas/geolocate/rssi
{ "drone_key":"DJI-1", "path_loss_exponent":2.7, "observations":[
    {"sensor_lat":42.300,"sensor_lon":-83.004,"rssi_dbm":-70,"frequency_hz":2437000000},
    {"sensor_lat":42.303,"sensor_lon":-83.000,"rssi_dbm":-68,"frequency_hz":2437000000},
    {"sensor_lat":42.297,"sensor_lon":-83.001,"rssi_dbm":-72,"frequency_hz":2437000000} ] }
```

`path_loss_exponent`: 2.0 open / 2.2 default / 2.7 suburban / 3.2 urban — higher
in clutter. All fixes appear on the scanner map under the **"Est. fixes"** layer
toggle (cyan = triangulated, amber = co-located/degenerate).

> **Important — co-located receivers can't triangulate.** If all your SDRs are on
> one laptop they sit at one point; multilateration is geometrically impossible
> and the backend returns `degenerate_geometry:true` with a range ring instead.
> To use methods C/D you must physically separate the receivers (long USB runs,
> or a second machine per receiver).

### E. Two Plutos as a coherent direction finder (AoA) — advanced
Your two ADALM-Plutos can be turned into a phase-coherent angle-of-arrival pair
(a poor-man's KrakenSDR). This is a hardware + DSP project, not turnkey:

1. Share a clock: feed one Pluto's `TX/RX` reference out to the other, or drive
   both from a common 40 MHz reference, so their LOs are coherent.
2. Capture both channels synchronously at the same center frequency.
3. Compute the phase difference between antennas spaced ≤ λ/2 apart to get an
   arrival angle, then submit it as a `bearing_deg` to method B/C above.

Until the coherent capture is built, treat the two Plutos as two *independent*
bearing sensors (method C) — that already gives an intersection fix.

---

## 4. Quick reference — endpoints added for this

| Endpoint | Purpose |
|----------|---------|
| `POST /api/v1/cuas/dji-decoder/ingest` | Push a decoded DroneID/RID record → fills card fields + plots GPS |
| `GET  /api/v1/sdr/toolchain` | PothosSDR/GNU Radio, Pluto probe, and gr-droneid source/install readiness |
| `GET  /api/v1/cuas/droneid/decode-capability` | DroneID capture/demod/turbo/deframe readiness summary |
| `POST /api/v1/cuas/geolocate/rssi` | RSSI multilateration (separated receivers) |
| `POST /api/v1/cuas/geolocate/bearings` | Single bearing cone or multi-bearing intersection |
| `GET  /api/v1/cuas/geolocate/fixes` | Latest fix per drone (map overlay source) |
| `GET  /api/v1/cuas/geolocate/rssi-range` | Preview RSSI→range for a frequency/exponent |
| `droneid_jsonl_ingest.py` | Decoder-output → ingest bridge (`--self-test`, `--file`, `--cmd`) |

All passive: receive, decode, estimate, display. Nothing here transmits.
