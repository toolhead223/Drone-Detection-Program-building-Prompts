Below is a master feature list for a serious passive drone signals-intelligence / drone detection SDR app. I’d organize it around four layers:

Detect → Identify → Locate → Display/Report

Master Feature List: Drone SIGINT / SDR Detection App
1. RF Device Management
Feature	Purpose
SDR auto-detection	Detect connected RTL-SDR, HackRF, PlutoSDR, HamGeek/AD9363, USRP-style devices
Device health panel	Show temperature, sample rate, dropped samples, gain, clock status, USB status
Multi-SDR support	Use several receivers at once for wider coverage or location estimation
SDR role assignment	Assign devices as scanner, Remote ID receiver, 2.4 GHz monitor, 5.8 GHz monitor, reference receiver, etc.
Frequency capability check	Prevent invalid tuning outside each SDR’s supported range
Antenna profile selection	Save antenna gain, type, band, beamwidth, and orientation
Clock/source status	Show internal clock, external 10 MHz, PPS, GPSDO, or unknown timing source
Calibration tools	Frequency correction, gain calibration, noise-floor calibration, phase calibration
IQ recording	Save raw IQ captures for replay, evidence, and testing
IQ replay mode	Replay recorded drone/RF events through the app without live hardware
2. RF Spectrum Monitoring
Feature	Purpose
Wideband spectrum view	Live FFT display of selected band
Waterfall display	Time-history view of RF activity
Multi-band scanner	Scan 433 MHz, 868/915 MHz, 2.4 GHz, 5.8 GHz, and custom bands
Band presets	Common drone/RC/video/Remote ID bands
Noise floor tracker	Learn normal background RF levels
Adaptive thresholding	Detect signals above local baseline instead of fixed levels
Peak detection	Find active carriers and bursts
Occupied bandwidth estimator	Estimate signal width
Channel activity timeline	Show when each frequency becomes active/inactive
Burst detector	Detect short packet-like transmissions
Frequency hopping detector	Track hopping or rapidly changing channels
Signal persistence scoring	Distinguish constant Wi-Fi from moving intermittent links
Signal classification tags	Unknown OFDM, Wi-Fi-like, Bluetooth-like, telemetry-like, Remote ID, etc.
3. Remote ID Detection
Feature	Purpose
Bluetooth Remote ID receiver	Detect BLE-based Remote ID broadcasts
Wi-Fi NAN / beacon Remote ID receiver	Detect Wi-Fi-based Remote ID where supported
Open Drone ID decoder	Decode Remote ID message structures
Drone serial/session ID display	Show broadcast drone identifier where legally available
Drone GPS location display	Plot broadcast drone latitude/longitude
Drone altitude display	Show altitude above takeoff or sea level where provided
Drone speed and heading	Display velocity and direction
Operator/control station location	Display pilot/controller point if broadcast
Home/takeoff location	Display takeoff/home point if broadcast
Emergency/status flags	Show Remote ID status warnings
Message age indicator	Show whether Remote ID data is fresh or stale
Remote ID confidence score	Score based on decode quality, message age, and consistency
Remote ID history trail	Store movement track over time
Multiple drone handling	Track and display several Remote ID drones at once
4. Drone RF Signature Detection
Feature	Purpose
OFDM burst detection	Detect OFDM-like drone/video/control links
Symbol timing diagnostics	Show symbol boundaries, like your MATLAB test image
Constellation diagnostics	Visualize demodulation quality during tests
Bandwidth fingerprinting	Estimate whether signal resembles narrow telemetry, Wi-Fi-like, video, etc.
Packet timing analysis	Measure repetition rate and burst spacing
Link behavior profile	Track how signal changes with movement/distance
Frequency-hop pattern logging	Detect repeated hop sequences
RF fingerprint database	Store known drone/controller RF patterns from controlled tests
Known-drone profiles	Profiles for your own drones, test modules, and known training signals
Unknown-signal labeling	Mark suspicious RF without falsely calling it a drone
Classification confidence	Output “confirmed,” “likely,” “possible,” or “unknown”
False-positive suppression	Reduce Wi-Fi/Bluetooth/router/phone misclassification
Environment learning	Learn normal local RF environment over time
5. Drone and Controller Location Features
Feature	Purpose
Remote ID direct location	Plot drone/operator coordinates from broadcast Remote ID
Receiver location display	Show each SDR sensor on the map
Single-receiver RSSI estimate	Show rough proximity based on signal strength
Directional antenna bearing mode	Show bearing cone when using a directional antenna
Manual bearing input	Let user enter compass bearing from antenna sweep
Bearing intersection	Estimate location from two or more bearing lines
RSSI multilateration	Estimate rough location using multiple receivers’ signal strength
TDOA support	Time-difference-of-arrival location with synchronized receivers
AoA/phase-difference support	Angle-of-arrival estimation with coherent receivers/antenna arrays
Uncertainty circle	Show estimated error radius instead of fake precision
Confidence heatmap	Show likely source area based on receiver data
Moving-source tracking	Track changing location over time
Kalman/smoothing filter	Smooth noisy location estimates
Controller/drone separation	Distinguish drone signal from controller signal when possible
Stale-location warning	Mark old data as expired or low-confidence
6. Map and Geospatial Display
Feature	Purpose
Live map dashboard	Central map showing drones, sensors, bearings, and alerts
Drone icon layer	Show detected drones
Controller/operator icon layer	Show Remote ID operator point if available
Receiver/sensor layer	Show SDR station locations
RF heatmap layer	Display signal-strength coverage
Bearing cone layer	Directional antenna direction and uncertainty
Estimated area circle	Rough source location zone
Drone track trail	Historical path over time
Altitude display	2D map plus altitude labels
Geofence zones	Mark protected areas, property boundaries, no-fly zones
Alert radius	Notify when drone enters a configured area
Time slider	Replay drone/RF activity over time
Layer toggles	Remote ID, RF detections, sensors, heatmaps, alerts, tracks
Offline map support	Use cached maps without internet
Export map snapshot	Save event image/report
7. Alerting and Event Detection
Feature	Purpose
New drone alert	Notify when a new drone appears
Drone entering zone alert	Alert when drone enters protected radius
Operator nearby alert	Alert when Remote ID controller point is close
Unknown RF burst alert	Alert on suspicious drone-like signal
Repeated activity alert	Detect recurring drone activity at same time/place
High-confidence alert	Only trigger when detection confidence exceeds threshold
Low-confidence queue	Store uncertain detections for review
Audio alert	Optional sound notification
Desktop/mobile notification	Push alert to UI/device
Alert severity levels	Info, watch, warning, critical
Alert acknowledgement	Operator can mark reviewed/ignored
Alert suppression rules	Avoid repeated alerts from same drone/session
8. Evidence, Logging, and Reporting
Feature	Purpose
Event timeline	Chronological list of detections
RF snapshot storage	Save spectrum/waterfall image at detection time
Raw IQ clip storage	Save short IQ capture around detection
Remote ID message log	Store decoded ID/location/status messages
Sensor metadata log	SDR, antenna, gain, sample rate, GPS, clock info
Detection confidence log	Store why the app classified the event
Export CSV/JSON	Export structured detection data
Export KML/GeoJSON	Export tracks and locations for maps
PDF incident report	Generate human-readable report
Chain-of-custody notes	Optional notes for evidence handling
Operator annotations	Add manual observations/photos/comments
Screenshot/report button	One-click save of current event state
Replay event mode	Reopen an old detection with map, spectrum, and logs
9. Multi-Sensor Network Features
Feature	Purpose
Remote sensor nodes	Run SDR receivers on multiple PCs/Raspberry Pi/Jetson nodes
Central server dashboard	Aggregate all sensors into one app
Sensor heartbeat	Show which nodes are online/offline
Time sync monitor	Show NTP/PTP/GPS clock quality
Sensor GPS location	Each receiver reports its own location
Distributed scanning	Assign different sensors to different frequency bands
Cross-sensor correlation	Match same signal seen by multiple receivers
Network latency display	Useful for TDOA and alert timing
Sensor role automation	Automatically choose best sensor for active signal
Edge processing	Let remote node detect locally and send summaries
Raw IQ forwarding option	Send short IQ clips to central server when needed
10. Classification and Analytics
Feature	Purpose
Signal feature extraction	Bandwidth, burst length, power, modulation hints, hop rate
Drone-likeness score	Overall probability-style rating
Known-device matching	Compare against saved drone profiles
Unknown emitter tracking	Track non-Remote-ID RF sources over time
Movement correlation	Detect if signal strength changes like a moving airborne source
RF environment baseline	Learn normal devices in the area
False-positive database	Store known routers, phones, cameras, Bluetooth sources
Machine-learning classifier	Optional classifier trained on labeled RF captures
Explainable classification	Show why a signal was labeled likely drone
Confidence decay	Reduce confidence as data gets old
Multi-factor fusion	Combine Remote ID, RF signal, bearing, RSSI, and map movement
11. Drone Database and Profile Management
Feature	Purpose
Known drone library	Store test drones and their observed RF behavior
Manufacturer/model profiles	Store expected bands, bandwidths, Remote ID behavior
Remote ID module profiles	Store known test modules
Controller profiles	Track known controller RF signatures
Custom profile builder	Build a profile from controlled test flights
Profile comparison	Compare live signal to known profile
Profile confidence	Show match strength
Notes and attachments	Add photos, screenshots, or flight logs
Import/export profiles	Share profiles across app installs
12. User Interface Features
Feature	Purpose
Main tactical dashboard	Map, spectrum, alerts, and drone list in one view
Drone detail panel	ID, location, altitude, speed, heading, confidence
Signal detail panel	Frequency, bandwidth, SNR, RSSI, burst pattern
Sensor detail panel	SDR status, gain, sample rate, clock, GPS
Split-screen map/spectrum	See RF and location together
Pop-out windows	Separate waterfall, map, event log, constellation view
Dark tactical theme	Better visibility for monitoring
Configurable layouts	Save workspace presets
Operator mode	Simplified view for real-time use
Analyst mode	Full RF diagnostics and logs
Test/lab mode	Replay, simulated signals, profile building
Color-coded confidence	Confirmed, likely, possible, unknown
Quick filters	Show only confirmed drones, unknown RF, alerts, etc.
13. Testing and Simulation Features
Feature	Purpose
Built-in test signal generator	Software-only synthetic RF/event tests
Remote ID sample replay	Test decoder with known sample messages
IQ file replay	Reprocess recorded captures
Simulated drone route	Feed fake drone GPS path to map layer
False-positive test mode	Test against Wi-Fi/Bluetooth-heavy recordings
Multi-drone simulation	Test UI with many drones at once
Sensor outage simulation	Test what happens when receiver drops offline
Location-error test	Compare estimated location vs known truth
Controlled flight log import	Import real drone telemetry for comparison
Detection scoring report	Show detection rate, false positives, missed detections
Regression test suite	Make sure new code does not break detection features
14. Configuration and Presets
Feature	Purpose
Band scan presets	433, 868, 915, 2.4 GHz, 5.8 GHz, custom
SDR presets	Per-device sample rate, gain, bandwidth, correction
Antenna presets	Omni, patch, Yagi, panel, helical
Detection thresholds	Adjustable signal detection sensitivity
Alert zones	Save protected areas and radii
Map source settings	Online/offline map options
Data retention settings	Decide how long logs/IQ files are stored
Privacy controls	Avoid collecting unnecessary personal data
Export settings	Configure report formats
Startup profiles	“Portable field kit,” “fixed sensor,” “lab test,” etc.
15. Safety, Legal, and Compliance Features
Feature	Purpose
Passive-only mode	Ensures app only receives and analyzes
Transmit lockout	Prevent accidental SDR transmission
No-jamming guardrails	Prevent interference-related functions
Legal-use warning	Remind user the app is for authorized monitoring
Sensitive-data handling	Limit storage of operator info unless needed
Audit log	Track user actions and exports
Role-based access	Admin, analyst, viewer modes
Evidence integrity hash	Hash saved IQ clips/reports
Data redaction	Redact IDs/locations in shared reports
Location privacy controls	Blur or reduce precision for reports when needed
Core Features I Would Prioritize First

For a serious working version, build these before anything fancy:

Priority	Feature
1	Remote ID detection and map plotting
2	Live SDR spectrum/waterfall
3	Drone/event list with confidence levels
4	Raw IQ recording and replay
5	2.4 GHz / 5.8 GHz burst detection
6	False-positive suppression for Wi-Fi/Bluetooth
7	Sensor GPS/location display
8	Signal-strength timeline
9	Directional antenna bearing mode
10	Report/export system
Best Dashboard Layout

A strong layout would look like this:

┌──────────────────────────────────────────────────────────────┐
│ TOP BAR: SDR status | GPS | clock sync | active alerts        │
├───────────────────────────────┬──────────────────────────────┤
│ LIVE MAP                      │ DRONE / SIGNAL LIST           │
│ - drone locations             │ - confirmed Remote ID drones   │
│ - operator points             │ - likely RF drones             │
│ - sensor locations            │ - unknown RF signals           │
│ - bearing cones               │ - confidence score             │
│ - heatmap                     │                              │
├───────────────────────────────┼──────────────────────────────┤
│ SPECTRUM / WATERFALL          │ SELECTED EVENT DETAILS         │
│ - active band                 │ - frequency                    │
│ - burst markers               │ - bandwidth                    │
│ - Remote ID decode marker     │ - RSSI/SNR                     │
│                               │ - ID/location/altitude         │
└───────────────────────────────┴──────────────────────────────┘
Good Detection Labels

Use careful labels so the app does not overclaim:

Label	Meaning
Confirmed Remote ID Drone	Valid Remote ID decoded
Confirmed Known Test Drone	Matches your own controlled test profile
Likely Drone RF	Signal behavior strongly matches known drone link
Possible Drone RF	Drone-like signal, but not enough proof
Unknown OFDM Signal	Digital OFDM-like signal detected
Known Wi-Fi/Bluetooth	Likely normal background device
Background RF	Normal environment activity
Best Overall Feature Goal

The app should not just say “drone found.” It should say:

What was detected?
How was it detected?
Where is it probably located?
How confident is the app?
What evidence supports that conclusion?
Can the event be replayed and verified later?

That makes the system much more useful, safer, and more professional.

Implementation Readiness Checklist - Audited 2026-06-13

Legend:
- [x] Ready: front end, back end, and required hardware/config path verified.
- [~] Partial: software exists, but at least one hardware/config path is missing, busy, or not fully wired in the dashboard.
- [ ] Not ready: planned or materially incomplete.

Priority drone features:

- [x] SDR auto-detection and role readiness - backend and dashboard ready; active SDR readiness now finds HackRF, ADALM-PLUTO via `ip:192.168.2.11`, and RTL-SDR via `rtl_test`.
- [~] Remote ID detection and map plotting - backend decoder, drone list, and map path ready; BLE Remote ID path ready via bleak; Wi-Fi Remote ID still needs WHISPERCATCH_WIFI_IFACE configured for the Alfa adapter.
- [x] Live SDR spectrum/waterfall and multi-band scanning - backend WebSocket/table path ready; active SDR band plan reported 5/5 drone bands actionable through HackRF readiness.
- [x] Drone/event list with confidence and evidence labels - dashboard and API verified with DJI Mini 3, Autel, Parrot, DJI O4-style, and Standards-based Remote ID sample contacts.
- [x] Raw IQ recording - backend HackRF/Pluto capture endpoint, capture listing, status stream, and dashboard replay/evidence controls exist.
- [x] IQ replay mode - capture files can be analyzed and replay plans/chunks can be prepared through `/api/v1/sdr/replay/analyze`, `/api/v1/sdr/replay/plan`, and the dashboard IQ file replay panel; protocol-specific re-decode still depends on the relevant decoder.
- [x] 2.4 GHz / 5.8 GHz burst detection - live one-click scan returned a DJI 2.4 GHz detection; active readiness reports HackRF coverage for 2.4, 5.2, and 5.8 GHz bands.
- [x] False-positive suppression for Wi-Fi/Bluetooth/background RF - UPL1B rules, whitelist/blacklist, protocol analysis, and evidence labels are implemented and tested.
- [~] Sensor GPS/static location display - API and dashboard are ready and stale San Diego defaults are now ignored; gpsd is disabled/no fix in the current hardware run, so a real static position or GPS fix is still required.
- [x] Signal-strength timeline and track history - tracks, RSSI, history replay, and export APIs are implemented and tested.
- [~] Directional antenna bearing mode - range validation and multi-sensor range estimate APIs exist; manual bearing cone workflow and antenna calibration UI are still incomplete.
- [x] Report/export system - CSV, GeoJSON, KML, and CoT export routes and dashboard buttons are ready.

Current connected-hardware/config result:

- [x] HackRF One - active SDR readiness found a HackRF One.
- [x] ADALM-PLUTO - local libiio context still fails on Windows, but network libiio works at `ip:192.168.2.11`; readiness and Pluto bridge defaults now auto-detect that URI.
- [x] RTL-SDR V4 - active SDR readiness now uses `rtl_test -t` and detects the Nooelec NESDR/RTL-SDR path cleanly.
- [~] Alfa USB Wi-Fi - adapter is present, but Wi-Fi Remote ID is not ready until WHISPERCATCH_WIFI_IFACE is set to the monitor-mode interface.
- [x] BLE Remote ID software path - bleak is installed and the BLE worker readiness is ready.
- [ ] GPS/gpsd - gpsd is disabled/no fix in this run; heatmap observations without explicit coordinates correctly return 409 instead of using placeholder coordinates.

Verification run 2026-06-13:

- [x] `python -m pytest` -> 135 passed, 1 skipped after SDR/Pluto diagnostic fixes.
- [x] `python wcs_drone_test.py http://127.0.0.1:8899` -> 10/10 passed after Pluto URI auto-detect fix. Live one-click scan, Remote ID decode, AeroScope panel, multi-brand classification, and FPV ingest passed.
- [~] `python wcs_feature_test.py --base http://127.0.0.1:8899` -> 27/29 passed; remaining failures were P25 database/reload on the temporary backend. Drone ingest, tracks, field coverage, heatmap, stale-coordinate rejection, UPL1B, CoT, keys, and Pluto detection passed.
- [~] `python test_hardware.py` -> timed out after 304 seconds; it is a P25 station sweep script, not a bounded drone-SDR readiness test.
- [x] `python test_hardware.py --base http://127.0.0.1:8899/api/v1 --hardware-only --active-sdr` -> completed as a bounded hardware smoke test; reported HackRF, ADALM-PLUTO, RTL-SDR, and Alfa Wi-Fi connected, and 5/5 drone bands ready.
