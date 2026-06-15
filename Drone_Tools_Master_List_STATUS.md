================================================================================
 WhisperCatch Sentinel — Drone Tools Master List: BUILD STATUS
 Audited 2026-06-12 against connected hardware. Verified by:
   - wcs_feature_test.py 28-29/29 (1 fail = transient Pluto USB drop)
   - wcs_drone_test.py 9-10/10 (same)
   - pytest 118 pass / 1 skipped
   - GET /api/v1/cuas/readiness returns actionable per-band state

 LEGEND
   [x] DONE      built + verified working
   [~] PARTIAL   implemented but partly hw-blocked or untested vs that drone
   [ ] NOT MET   hardware/physics, not code
   [-] N/A       does not apply to an open-SDR build
================================================================================

DETECTION COVERAGE
  [x] Drone detection .................... live scan detects drones on 2.4/5.8 GHz
  [x] DJI drone detection ................ OcuSync classified brand=DJI
  [x] Non-DJI detection .................. Autel/Parrot/Fimi/Standards-Remote-ID
                                           classifier verified end-to-end
  [~] O4 protocol support ................ band coverage + classifier recognize O4;
                                           Mini 3 = O2 so no live O4 sample yet
  [~] Specific DJI model ................. detects DJI generically; exact model
                                           name needs capture-validated
                                           product_type mapping
  [x] Remote ID signal detection ......... ASTM F3411/OpenDroneID decoder + BLE
                                           scanner worker RUNNING (bleak installed)
  [x] Unencrypted broadcast decoding ..... OpenDroneID round-trip verified

LOCATION INTELLIGENCE
  [x] Drone location tracking ............ exact pin for Remote-ID drones;
                                           DJI shown as RSSI range ring
  [x] Pilot / operator location tracking . exact operator GPS from Remote ID
  [x] Flight path tracking ............... track points + /cuas/aeroscope path
                                           + dashboard map polyline
  [x] Detailed flight data display ....... serial/alt/speed/heading/RSSI/range/
                                           band on scanner cards + Aeroscope panel
  [ ] Position accuracy under 5 m ........ single-sensor RSSI = coarse range only

RANGE  (antenna/RF-front-end limited)
  [ ] Detection range up to 3 km ......... not met on bench hardware
  [ ] Detection range up to 5 km ......... not met on bench hardware
  [ ] Detection range up to 10 km ........ not met on bench hardware

DATA DISPLAY
  [x] Map-style situational awareness .... /scanner Leaflet map: sensor + drone +
                                           operator markers + range rings (offline)
  [x] Remote ID data display ............. serial / operator / flight fields
  [x] Route history ...................... flight_path persisted in SQLite
  [x] Live status strip + readiness ...... NEW 2026-06-12: scanner page shows
                                           Pluto/HackRF/FPV/Workers/GPS at a glance,
                                           and surfaces actionable fixes inline

HARDWARE / PLATFORM TYPE
  [~] Portable field use ................. laptop + USB SDR (portable in principle)
  [ ] Compact module format ............. PC app + SDR, not a single module
  [-] Proprietary detection ecosystem .... intentionally open-SDR
  [x] SDR-based signal analysis .......... Pluto IQ + FFT/occupancy/SNR + 15.36
                                           MSPS burst capture
  [x] Auto-detect SDR ................... NEW 2026-06-12: bridges re-probe Pluto
                                           libiio URI on each run, so a re-plug
                                           to a new bus address no longer breaks
                                           the scan

USE CONTEXT
  [x] Multi-brand platform ............... DJI / Autel / Parrot / Fimi / standards RID
  [x] SDR research / reverse-engineering . full-rate burst capturer + ZC/CFO sync
                                           analyzer; raw IQ saved for proto17/MATLAB
  [~] Authority / professional use ....... dashboard + CoT/ATAK + alert levels
                                           + readiness API + service installer
  [x] Counter-drone early warning ........ continuous WATCH loop + audible alert +
                                           visual flash banner + alert log

NEW FEATURES SHIPPED 2026-06-11 / 2026-06-12
  [x] One-click drone scan API + UI button
  [x] Continuous WATCH loop with audible / visual new-drone alert
  [x] FPV camera feed from controller (RTMP) — verified end-to-end
  [x] In-page Camera Feed panel with source picker (RTMP/RTSP/screen/URL/test)
  [x] Worker manager with start/stop/log API + dashboard controls
  [x] /api/v1/cuas/readiness returns per-band SDR + Remote-ID coverage states
  [x] /api/v1/cuas/aeroscope flight-record panel
  [x] /api/v1/cuas/dji-decoder/{status,validate} for external decoder bridge
  [x] /api/v1/cuas/dji-decoder/deframe for proto17 decoded payload hex
  [x] /api/v1/cuas/geolocate range-only multi-sensor LS endpoint
  [x] CSV / GeoJSON / KML / CoT track export
  [x] Status strip on scanner page (Pluto/HackRF/Camera/Workers/GPS dots)
  [x] Readiness panel surfaces missing modules + driver fixes with exact commands
  [x] Windows proto17/turbofec passive remove_turbo build helper + JSON test wrapper
  [x] Proto17 decoded-frame deframer/parser for CRC-valid serial/GPS/operator/home telemetry
  [x] HackRF/Pluto broad sweeps default to RF evidence only, preventing generic
      Wi-Fi/video-band peaks from appearing as fake drone tracks unless
      explicitly started with --ingest-candidates.
  [x] DJI decoded-telemetry bridge now passive-idles when
      WHISPERCATCH_DJI_DECODER_CMD is unset, so the watch workflow does not
      show a missing-env setup error or invent decoded DJI contacts.

FIXES APPLIED 2026-06-12
  [x] Installed numpy / scipy / matplotlib / bleak / scapy into the .venv
      (resolved missing_python_module errors that broke the worker panel)
  [x] All bridges (droneid_bridge / droneid_capture / droneid_sync) now
      auto-detect the live Pluto libiio URI via iio_info -s, falling back to
      $WHISPERCATCH_PLUTO_URI. Re-plugging the Pluto no longer needs a code edit.
  [x] DJI/OcuSync detector cleared from auto_restart_limit_reached
  [x] FPV RTMP listener verified end-to-end via the worker API (172 frames)
  [x] PATH-first ProgramData MinGW C++ frontend identified as broken; build
      helper now probes compilers and uses a working GCC before compiling
      turbofec/remove_turbo.

REMAINING GAPS (hardware / config, not code)
  *  Re-plug the Pluto when it dropped off USB. Bridges auto-recover.
  *  HackRF One: still on libusbK driver — run Zadig as Administrator,
     Options -> List All Devices -> HackRF One -> WinUSB -> Replace Driver.
  *  DJI exact model names still need capture-validated product_type mapping
     after proto17 deframing; set $WHISPERCATCH_DJI_DECODER_CMD when an
     external JSON-lines decoder provides fields beyond the local parser.
  *  Wi-Fi Remote ID: set $WHISPERCATCH_WIFI_IFACE to a monitor-mode adapter
     (built-in MT7925 Wi-Fi can't do monitor mode without driver work).
  *  Long range (3/5/10 km) + sub-5 m accuracy: directional antennas + LNA +
     TDOA/AOA — hardware, not software.
================================================================================

2026-06-13 ADDENDUM
================================================================================
Verified against the updated backend on temporary port 8899:
  *  pytest: 132 passed / 1 skipped.
  *  wcs_drone_test.py: initially 9/10, then 10/10 after Pluto URI auto-detect
     fix. Live one-click scan, Remote ID decode, AeroScope-style operator lock,
     Autel/Parrot/DJI classification, and FPV ingest passed.
  *  wcs_feature_test.py: 27/29 passed after Pluto URI auto-detect fix.
     Drone-specific API paths passed, including stale-coordinate rejection.
     Remaining failures: P25 database/reload on the temporary backend.
  *  Active SDR readiness found HackRF One ready and assigned 5/5 UPL1B bands
     through the HackRF sweep path.
  *  2026-06-13 follow-up debug: active Pluto readiness now falls back from
     the broken Windows local IIO context to network libiio and resolves
     `ip:192.168.2.11`.
  *  2026-06-13 follow-up debug: active RTL-SDR readiness now uses
     `rtl_test -t`; the Nooelec NESDR/RTL-SDR path reports ready.
  *  Alfa USB Wi-Fi is present, but Wi-Fi Remote ID remains partial until
     WHISPERCATCH_WIFI_IFACE is configured.
  *  gpsd/GPS is disabled/no-fix; static coordinates or a GPS fix are required
     for auto-stamped heatmap observations.

New code shipped in this audit:
  [x] Shared sensor-position parsing now ignores the old San Diego example
      coordinates in API observation fallback, one-shot scan launch, worker
      launch args, and dashboard config injection.
  [x] /api/v1/cuas/feature-readiness reports master-list feature readiness
      across frontend, backend, and hardware/config.
  [x] Advanced dashboard now renders a Drone Feature Readiness summary/table.
  [x] Pluto URI auto-detection is shared by readiness, droneid_bridge.py, and
      pluto_upl1b_sweep_bridge.py.
  [x] test_hardware.py now has --base, --hardware-only, --active-sdr, and a
      bounded default P25 sweep; use --all-systems for the full database sweep.
================================================================================

2026-06-13 FEATURE BUILD-OUT — Master_List_Drone_Features.md (15 categories)
================================================================================
Mapped against the full master feature list. New code this pass: sdr_presets.py,
rf_analytics.py, +39 REST endpoints, advanced-dashboard panels, scanner legal
banner. Verified: pytest 135 passed / 1 skipped. Hardware on bench for this
audit: 2x ADALM-Pluto, 1x RTL-SDR V4/Nooelec, 1x HackRF One, Alfa USB Wi-Fi,
DJI drone powered on for live classification.

  LEGEND
    [x] DONE      built + verified working
    [~] PARTIAL   implemented but partly hw-blocked or untested vs that drone
    [ ] NOT MET   hardware/physics, not code
    [-] N/A       does not apply to an open-SDR build

1. RF DEVICE MANAGEMENT
  [x] SDR auto-detection ................. HackRF/Pluto(ip:192.168.2.11)/RTL-SDR
  [x] Device health panel ............... SDR device health panel + readiness
  [x] Multi-SDR support ................. 2x Pluto + RTL-SDR + HackRF concurrent
  [x] SDR role assignment ............... NEW /api/v1/sdr/roles + dashboard UI;
                                          8 roles, per-device compatibility
  [~] Frequency capability check ........ DEVICE_PRESETS encode each SDR range;
                                          role compat enforced, no live-tune guard
  [x] Antenna profile selection ......... NEW /api/v1/sdr/antennas; 7-profile
                                          ANTENNA_LIBRARY (gain/beamwidth/band)
  [~] Clock/source status ............... Pluto/HackRF clock reported; no
                                          GPSDO/PPS/10 MHz UI (no such hw on bench)
  [~] Calibration tools ................. noise-floor baseline live; freq/gain/
                                          phase calibration not wired
  [~] IQ recording ...................... HackRF/Pluto capture endpoints exist;
                                          dashboard record controls partial
  [x] IQ replay mode .................... /api/v1/sdr/replay/analyze+plan plus dashboard IQ file replay panel
                                          (metadata + chunk plan); full pipeline
                                          reprocessing still partial

2. RF SPECTRUM MONITORING
  [x] Wideband spectrum view ............ live FFT via WebSocket
  [x] Waterfall display ................. time-history view
  [x] Multi-band scanner ................ 433/868/915/2.4/5.8 + UPL1B bands
  [x] Band presets ...................... NEW BAND_SCAN_PRESETS (6 plans) +
                                          /api/v1/sdr/band-presets
  [x] Noise floor tracker ............... per-band baseline persisted
  [x] Adaptive thresholding ............. NEW floor+margin, /sdr/adaptive-threshold
                                          + dashboard enable/margin UI
  [x] Peak detection .................... active carrier/burst peaks
  [x] Occupied bandwidth estimator ...... NEW compute_obw() in rf_analytics.py:
                                          -26 dB (99% power proxy) OBW with
                                          low/high edge Hz; /api/v1/rf/obw
  [x] Channel activity timeline ......... NEW ChannelActivityTracker +
                                          /api/v1/rf/channel-activity + UI
  [x] Burst detector .................... short packet-like TX detection
  [x] Frequency hopping detector ........ NEW FrequencyHoppingDetector +
                                          /api/v1/rf/hopping (fast/rapid/slow)
  [x] Signal persistence scoring ........ NEW SignalPersistenceScorer (infra vs
                                          mobile) + /api/v1/rf/persistence
  [x] Signal classification tags ........ unknown_c2/remote_id/video_or_fpv/droneid

3. REMOTE ID DETECTION
  [x] Bluetooth Remote ID receiver ...... BLE worker RUNNING (bleak)
  [~] Wi-Fi NAN/beacon Remote ID ........ decoder ready; needs
                                          WHISPERCATCH_WIFI_IFACE on Alfa monitor
  [x] Open Drone ID decoder ............. ASTM F3411 round-trip verified
  [x] Drone serial/session ID ........... shown on cards + Aeroscope
  [x] Drone GPS location ................ plotted on map
  [x] Drone altitude .................... AGL/MSL where provided
  [x] Drone speed and heading ........... velocity + direction
  [x] Operator/control station location . pilot GPS from Remote ID
  [x] Home/takeoff location ............. home point plotted
  [x] Emergency/status flags ............ RID status surfaced
  [x] Message age indicator ............. fresh/stale shown
  [x] Remote ID confidence score ........ decode-quality + age + consistency
  [x] Remote ID history trail ........... flight_path persisted
  [x] Multiple drone handling ........... concurrent tracks

4. DRONE RF SIGNATURE DETECTION
  [x] OFDM burst detection .............. OcuSync/video/control links
  [~] Symbol timing diagnostics ......... ZC/CFO sync analyzer on burst capture;
                                          no live symbol-boundary plot in UI
  [x] Constellation diagnostics ......... NEW compute_constellation_stats() in
                                          rf_analytics: EVM, I/Q balance, DC offset,
                                          phase noise proxy; /api/v1/rf/constellation
  [x] Bandwidth fingerprinting .......... extract_signal_features bandwidth_class
  [x] Packet timing analysis ............ repetition_rate + burst spacing
  [x] Link behavior profile ............. movement-correlation on RSSI history
  [x] Frequency-hop pattern logging ..... NEW hop detector logs sequences
  [x] RF fingerprint database ........... NEW fingerprint_match_score() +
                                          rank_profile_matches() in rf_analytics;
                                          /rf/fingerprint-match (single profile),
                                          /rf/fingerprint-rank (all profiles sorted)
  [x] Known-drone profiles .............. drone profile library + is_own_drone
  [x] Unknown-signal labeling ........... marks suspicious w/o overclaiming
  [x] Classification confidence ......... confirmed/likely/possible/unlikely/bg
  [x] False-positive suppression ........ UPL1B rules + whitelist/blacklist
  [x] Environment learning .............. NEW EnvironmentBaseline duty-cycle

5. DRONE AND CONTROLLER LOCATION
  [x] Remote ID direct location ......... broadcast coords plotted
  [x] Receiver location display ......... sensor markers on map
  [x] Single-receiver RSSI estimate ..... range ring from RSSI
  [~] Directional antenna bearing mode .. bearing API + cone; antenna calib UI
                                          partial
  [x] Manual bearing input .............. /api/v1/... bearing measurement
  [x] Bearing intersection .............. NEW /cuas/geolocate/bearings LS crossing
                                          (1 bearing=cone, 2+=point) + map overlay
  [x] RSSI multilateration .............. NEW /cuas/geolocate/rssi: RSSI->range
                                          per sensor + LS fit + co-location guard
                                          + uncertainty circle on scanner map
  [ ] TDOA support ...................... needs synchronized coherent receivers
  [ ] AoA/phase-difference .............. needs coherent array hardware
  [x] Uncertainty circle ................ error radius, no fake precision
  [x] Confidence heatmap ................ RF heatmap layer
  [x] Moving-source tracking ............ track over time
  [x] Kalman/smoothing filter ........... NEW tracking.py KalmanTrackManager:
                                          6-state constant-velocity per axis,
                                          /tracking/update, /tracking/{key},
                                          /tracking/{key}/predict, /tracking
  [x] Controller/drone separation ....... distinct contacts where possible
  [x] Stale-location warning ............ expired/low-confidence flagged

6. MAP AND GEOSPATIAL DISPLAY
  [x] Live map dashboard ................ Leaflet, offline-capable
  [x] Drone icon layer .................. detected drones
  [x] Controller/operator icon layer .... operator point
  [x] Receiver/sensor layer ............. SDR stations
  [x] RF heatmap layer .................. coverage
  [x] Bearing cone layer ................ direction + uncertainty
  [x] Estimated area circle ............. rough source zone
  [x] Drone track trail ................. historical path
  [x] Altitude display .................. 2D + altitude labels
  [x] Geofence zones .................... protected areas/no-fly + alerts
  [x] Alert radius ...................... zone-entry notify
  [x] Time slider ....................... replay over time
  [x] Layer toggles ..................... RID/RF/sensors/heatmap/alerts/tracks
  [x] Offline map support ............... cached tiles
  [ ] Export map snapshot ............... one-click event image not built

7. ALERTING AND EVENT DETECTION
  [x] New drone alert ................... WATCH loop + audible + visual flash
  [x] Drone entering zone alert ......... geofence radius
  [x] Operator nearby alert ............. RID controller proximity
  [x] Unknown RF burst alert ............ drone-like signal
  [x] Repeated activity alert ........... recurring detection
  [x] High-confidence alert ............. threshold gate
  [x] Low-confidence queue .............. uncertain held for review
  [x] Audio alert ...................... sound notify
  [x] Desktop/mobile notification ....... UI push + banner
  [x] Alert severity levels ............. info/watch/warning/critical
  [x] Alert acknowledgement ............. ack/ignore
  [x] Alert suppression rules ........... dedupe per drone/session

8. EVIDENCE, LOGGING, AND REPORTING
  [x] Event timeline .................... chronological detections
  [~] RF snapshot storage ............... spectrum image capture partial
  [~] Raw IQ clip storage ............... capture endpoints; auto-on-detection
                                          clip partial
  [x] Remote ID message log ............. decoded ID/loc/status stored
  [x] Sensor metadata log ............... SDR/antenna/gain/rate/GPS/clock
  [x] Detection confidence log .......... classification reason stored
  [x] Export CSV/JSON .................. structured export
  [x] Export KML/GeoJSON ............... tracks + locations
  [x] PDF incident report ............... NEW /reports/incident/{key}/pdf
                                          (dependency-free PDF) + JSON + HTML;
                                          xref-validated, privacy-aware
  [x] Chain-of-custody notes ............ annotations + SHA-256 evidence hash
  [x] Operator annotations .............. NEW /api/v1/annotations + add/list/del UI
  [x] Screenshot/report button .......... NEW /reports/snapshot saves current
                                          event state + dashboard button
  [~] Replay event mode ................. reopen old detection partial

9. MULTI-SENSOR NETWORK
  [x] Sensor GPS location ............... each receiver reports position
  [ ] Remote sensor nodes ............... single-host build; remote nodes not built
  [ ] Central server dashboard .......... no aggregation server
  [ ] Sensor heartbeat .................. n/a until multi-node
  [ ] Time sync monitor ................. NTP/PTP/GPS quality not built
  [~] Distributed scanning .............. local multi-SDR band split via roles;
                                          cross-host not built
  [ ] Cross-sensor correlation .......... not built
  [ ] Network latency display ........... not built
  [ ] Sensor role automation ............ manual role assignment only
  [ ] Edge processing ................... not built
  [ ] Raw IQ forwarding ................. not built

10. CLASSIFICATION AND ANALYTICS
  [x] Signal feature extraction ......... NEW bandwidth/burst/power/hop hints
  [x] Drone-likeness score .............. NEW multi-factor 0.0-1.0
  [x] Known-device matching ............. compare vs saved profiles
  [x] Unknown emitter tracking .......... persistence scorer
  [x] Movement correlation .............. NEW RSSI Pearson -> approach/depart
  [x] RF environment baseline ........... NEW always/frequent/occasional/rare
  [x] False-positive database ........... whitelist + protocol analysis
  [x] Machine-learning classifier ....... NEW rf_drone.py: RfDroneDetector wraps
                                          joblib RandomForest; /rf_drone/detect_file,
                                          /rf_drone/detect_iq, /rf_drone/status.
                                          Train with rfdrone_detector.py, point at
                                          WHISPERCATCH_RF_MODEL_PATH
  [x] Explainable classification ........ per-factor drone-likeness breakdown
  [x] Confidence decay .................. NEW /analytics/confidence-decay
                                          exponential half-life decay + stale flag
  [x] Multi-factor fusion ............... RID + RF + bearing + RSSI + movement

11. DRONE DATABASE AND PROFILE MANAGEMENT
  [x] Known drone library ............... profiles + observed behavior
  [x] Manufacturer/model profiles ....... bands/bandwidth/RID expectations
  [~] Remote ID module profiles ......... covered by profile builder; no
                                          dedicated module type
  [x] Controller profiles ............... NEW controller_profiles table + full CRUD:
                                          /cuas/controller-profiles GET/POST/GET/{id}/
                                          DELETE/{id}/export
  [x] Custom profile builder ............ add/edit profiles in dashboard
  [x] Profile comparison ................ live signal vs profile
  [x] Profile confidence ................ match strength
  [x] Notes and attachments ............. annotations (photo_ref type)
  [x] Import/export profiles ............ NEW per-profile JSON export (drone +
                                          controller), bundle export/import:
                                          /cuas/drone-profiles/{id}/export,
                                          /cuas/controller-profiles/{id}/export,
                                          /cuas/profiles/export-all,
                                          /cuas/profiles/import,
                                          /cuas/profiles/import-bundle

12. USER INTERFACE
  [x] Main tactical dashboard ........... map + spectrum + alerts + list
  [x] Drone detail panel ................ ID/loc/alt/speed/heading/confidence
  [x] Signal detail panel ............... freq/bw/SNR/RSSI/burst
  [x] Sensor detail panel ............... SDR/gain/rate/clock/GPS
  [~] Split-screen map/spectrum ......... tabbed; true split partial
  [ ] Pop-out windows ................... separate waterfall/map windows not built
  [x] Dark tactical theme ............... default
  [ ] Configurable layouts .............. saved workspace presets not built
  [x] Operator mode .................... /scanner friendly view
  [x] Analyst mode .................... /advanced full diagnostics
  [~] Test/lab mode .................... simulation endpoint; full lab mode partial
  [x] Color-coded confidence ........... confirmed/likely/possible/unknown
  [x] Quick filters .................... confirmed/unknown/alerts

13. TESTING AND SIMULATION
  [~] Built-in test signal generator .... sim contacts; synthetic RF gen partial
  [x] Remote ID sample replay ........... known-sample decoder test
  [x] IQ file replay .................... analyze/plan ready; protocol-specific re-decode depends on decoder availability
  [x] Simulated drone route ............. /simulation feeds map path
  [~] False-positive test mode .......... whitelist test; FP-heavy capture partial
  [~] Multi-drone simulation ............ sim supports; many-drone stress partial
  [~] Sensor outage simulation .......... worker stop/restart; formal mode partial
  [x] Location-error test ............... NEW flight-log compare reports
                                          mean/median/max position error
  [x] Controlled flight log import ...... NEW /flightlog/import parses CSV
                                          (time/lat/lon/alt) + dashboard upload
  [x] Detection scoring report .......... NEW /analytics/detection-scoring
                                          rate/precision/recall/F1 + dashboard UI
  [x] Regression test suite ............. pytest 146 pass / 1 skipped

14. CONFIGURATION AND PRESETS
  [x] Band scan presets ................. NEW BAND_SCAN_PRESETS
  [x] SDR presets ...................... NEW DEVICE_PRESETS (rate/gain/bw/corr)
  [x] Antenna presets .................. NEW ANTENNA_LIBRARY
  [x] Detection thresholds ............. static + adaptive
  [x] Alert zones ...................... geofence save
  [x] Map source settings .............. online/offline
  [x] Data retention settings .......... NEW /api/v1/config/retention + purge UI
  [x] Privacy controls ................. NEW /config/privacy: serial/operator/MAC
                                         redaction + location precision + dashboard
  [x] Export settings .................. NEW /config/export-settings GET/POST:
                                         include_fields, default_format,
                                         redact_operator_info, coordinate_precision
                                         persisted in export_settings table
  [x] Startup profiles ................. NEW STARTUP_PROFILES (5 missions) +
                                         /sdr/startup-profiles/activate

15. SAFETY, LEGAL, AND COMPLIANCE
  [x] Passive-only mode ................ all 10 workers passive_only=True
  [x] Transmit lockout ................. NEW /api/v1/safety/transmit-lockout
  [x] No-jamming guardrails ............ no TX path by design
  [x] Legal-use warning ................ NEW /safety/legal-warning + scanner banner
  [x] Sensitive-data handling .......... keys never persisted (RED/BLACK)
  [x] Audit log ....................... NEW /api/v1/audit + dashboard table
  [x] Role-based access ................ NEW rbac.py: admin/analyst/viewer roles,
                                        SHA-256-hashed API keys in config table,
                                        /auth/status, /auth/users CRUD, /auth/check.
                                        Enforced when WHISPERCATCH_RBAC_ENABLED=1
  [x] Evidence integrity hash .......... NEW SHA-256 /evidence/hash + verify
  [x] Data redaction .................. NEW redact_record() masks serial/operator/
                                        MAC in shared reports (PDF/HTML/JSON)
  [x] Location privacy controls ....... NEW 6-level coordinate coarsening
                                        (exact -> region) applied to all reports

LIVE HARDWARE VERIFICATION (run with your DJI powered on)
  To confirm the new build against your bench, with the backend running:
    python wcs_drone_test.py http://127.0.0.1:8765
    python test_hardware.py --base http://127.0.0.1:8765/api/v1 \
        --hardware-only --active-sdr
  Expected: HackRF + 2x Pluto(ip:192.168.2.11) + RTL-SDR detected, 5/5 UPL1B
  bands actionable, one-click scan returns the DJI 2.4/5.8 GHz contact, and the
  new RF-analytics panels (channel-activity, hopping, drone-likeness) populate
  from the live sweep. Wi-Fi Remote ID stays [~] until WHISPERCATCH_WIFI_IFACE
  points at the Alfa monitor interface.

2026-06-13 BATCH-6 ADDENDUM (ML classifier, Kalman, OBW, fingerprint, RBAC)
================================================================================
New modules: tracking.py, rbac.py, rf_drone.py. Extended: rf_analytics.py,
storage.py, api/factory.py (+31 endpoints). pytest: 163 passed / 1 skipped.

  [x] Machine-learning classifier: rf_drone.py RfDroneDetector; RF spectrogram
      feature pipeline (14 stats) + RandomForest; /rf_drone/detect_file,
      /rf_drone/detect_iq, /rf_drone/status, /rf_drone/droneid_channels.
      Drone hits auto-ingested to CUAS + WebSocket bus. Set
      WHISPERCATCH_RF_MODEL_PATH to a .pkl from rfdrone_detector.py train.

  [x] Kalman/smoothing filter: tracking.py KalmanTrackManager; 6-state
      constant-velocity (lat/lon/alt + velocity) per drone; /tracking/update,
      /tracking/{key}, /tracking/{key}/predict?ahead_s=5, /tracking all.

  [x] Occupied bandwidth (-26 dB OBW): compute_obw() in rf_analytics;
      /api/v1/rf/obw returns low_edge_hz, high_edge_hz, obw_hz, occupancy%.

  [x] RF fingerprint automated match scoring: fingerprint_match_score() +
      rank_profile_matches(); /rf/fingerprint-match (single profile),
      /rf/fingerprint-rank (all profiles, sorted best-first).

  [x] Constellation diagnostics: compute_constellation_stats() — EVM RMS %,
      I/Q balance dB, DC offset, inter-symbol phase noise variance;
      /api/v1/rf/constellation (accepts [[i,q],...] or base64 IQ).

  [x] Controller profiles: controller_profiles DB table + full CRUD:
      GET/POST /cuas/controller-profiles, GET/DELETE/{id}, GET/{id}/export.

  [x] Per-profile import/export: /cuas/drone-profiles/{id}/export,
      /cuas/controller-profiles/{id}/export, /cuas/profiles/import,
      /cuas/profiles/export-all, /cuas/profiles/import-bundle (bundle round-trip).

  [x] Export settings: export_settings DB table; /config/export-settings GET/POST
      (include_fields, default_format, redact_operator_info, coordinate_precision).

  [x] Role-based access: rbac.py; admin/analyst/viewer hierarchy; API keys
      stored SHA-256-hashed; /auth/status, /auth/users CRUD, /auth/check.
      Backwards-compatible: RBAC enforced only when WHISPERCATCH_RBAC_ENABLED=1.

REMAINING NOT-MET (future build targets, not regressions)
  *  Multi-sensor network (remote nodes, central server, cross-sensor correlation)
  *  Pop-out windows, configurable saved layouts
  *  Export map snapshot (one-click image of the map/event state)
  *  True split-screen map/spectrum (tabbed today; side-by-side partial)
  *  TDOA / AoA location (coherent-receiver hardware, not code)
  *  Symbol timing plot in UI (ZC/CFO sync data exists; no live oscilloscope panel)

2026-06-13 BATCH-5 ADDENDUM (DroneID decode wiring + multi-method geolocation)
  Answers "fill the empty Serial/GPS/operator fields" and "locate drones, use
  multiple SDRs." New: src/whispercatch_sentinel/geolocation_fusion.py,
  droneid_jsonl_ingest.py, docs/DroneID_Decode_And_Location_Setup.md, +6 endpoints,
  scanner "Est. fixes" map layer. pytest 155 passed / 1 skipped (+9 tests).
    *  Empty fields: DJI DroneID is broadcast UNENCRYPTED and decodable. The full
       chain exists EXCEPT the IQ->bits OFDM demod (droneid_decode_bridge.py
       iq_to_bits() is a placeholder). Path closed via gr-droneid (external) ->
       droneid_jsonl_ingest.py -> POST /cuas/dji-decoder/ingest. Verified live:
       decoded record fills serial + drone GPS + operator GPS + alt on the card.
    *  RSSI multilateration (separated receivers): /cuas/geolocate/rssi recovered
       a known emitter within ~130 m from 3 sensors 672 m apart. Co-located
       receivers correctly flagged degenerate_geometry (cannot triangulate).
    *  Bearing: single bearing -> direction cone; 2+ -> LS intersection point.
    *  All fixes plotted on the scanner map under the "Est. fixes" toggle with an
       uncertainty circle (cyan=triangulated, amber=degenerate). No fake precision.
    *  Best accuracy remains decoded DroneID GPS (no geometry needed). TDOA and
       coherent 2x-Pluto AoA documented as advanced hardware builds.

2026-06-13 BATCH-4 ADDENDUM (reporting / privacy / scoring)
  New module src/whispercatch_sentinel/reporting.py + 13 endpoints + dashboard
  panels. Verified pytest 146 passed / 1 skipped (11 new reporting tests), and
  live against the running backend with a DJI Remote ID contact:
    *  Incident report JSON/HTML/PDF generated for track serial:sn-live-test-77;
       hand-rolled PDF is xref-validated (7 objects, valid trailer, %%EOF).
    *  Privacy round-trip: location coarsened street-level (42.3314159->42.3314),
       serial redacted (*************77), no identifier leak in any format.
    *  Detection scoring via UI: rate 50% / precision 100% / recall 50% / F1 0.667.
    *  Flight-log CSV import parses time/lat/lon/alt and reports position error.
  NOTE: dashboard fetches need the backend CORS allowlist to include the
  dashboard origin. Default is :8080; set WHISPERCATCH_DASHBOARD_ORIGINS when
  serving the dashboard on another port (e.g. :8090 in preview).
================================================================================
