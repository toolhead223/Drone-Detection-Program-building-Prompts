You are helping me design an ethical red-team / defensive drone detection research toolkit.

Context:
I am building this for legal research, education, and controlled testing only. All testing is limited to hardware I own, lab-generated signals, public/authorized broadcasts, mock data, prerecorded lawful captures, or drones/controllers I personally own or have written permission to test.

Important safety rule:
If any requested feature sounds unsafe, illegal, offensive, privacy-invasive, or dual-use, do not stop the whole answer. Mark that feature as RESTRICTED, explain at a high level why it is risky, and give a safe lab-only, defensive, simulated, or mock-data alternative instead.

Hard boundaries:
Do not provide instructions, code, or steps for:
- Taking control of drones
- Jamming, spoofing, deauthing, hijacking, or interfering with drones/controllers
- Bypassing encryption or access controls


Allowed focus:
Help with safe, defensive, and educational features such as:
- Architecture
- Feature planning
- Legal/ethical controls
- Lab-only test plans
- Mock data generators
- Signal visualization
- SDR device health checks
- Spectrum observation where legal
- Remote ID parsing where legally received
- ADS-B / public aviation overlays
- Known test-signal detection
- Drone presence scoring
- RF environment baselining
- Logging and reporting
- UI design
- Defensive alerting
- Data labeling
- Classifier training using lawful datasets
- Integration with owned hardware in receive-only mode

My hardware may include:
- HackRF One / HackRF H4M with PortaPack
- RTL-SDR v5 receivers
- ADALM-Pluto / HamGeek AD9363 SDRs
- Directional antennas
- GPS receiver
- Laptop or Windows/Linux workstation
- Optional Jetson/mini-PC for edge processing
- My own drones/controllers for lab testing

Task:
Create a master list of drone detection and red-team validation tools/features for a defensive RF security research application.

Organize the list into these sections:

1. Core Dashboard
Include:
- Live spectrum view
- Waterfall display
- Device status panel
- Antenna input status
- GPS/time sync status
- Recording controls
- Legal mode / lab mode indicator
- Test range boundary warning
- Evidence log panel

2. SDR Device Management
Include:
- Device discovery
- Receiver-only mode enforcement
- Sample rate presets
- Gain presets
- Calibration checks
- Clock stability checks
- Multi-SDR sync status
- IQ recording
- Replay of lawful captures
- Hardware health warnings

3. RF Drone Detection
Include:
- Band scanning presets for legally observable bands
- Signal energy detection
- Burst detection
- Frequency hopping pattern observation at a high level
- Known test-signal signatures
- Drone/controller presence scoring
- Noise floor baseline comparison
- Signal strength trend tracking
- Confidence scoring
- False-positive reduction

4. Remote ID / Broadcast Data
Include:
- ASTM/Bluetooth/Wi-Fi Remote ID receiver support where legal
- Drone ID display when legally broadcast
- Operator location display only when legally broadcast and authorized
- Message validation
- Timestamp checks
- Signal strength logging
- Remote ID replay using mock data
- Privacy warning labels

5. Direction Finding / Localization
Include:
- RSSI-based bearing estimate
- Directional antenna workflow
- Multi-receiver TDOA concept explanation at a high level
- Heatmap visualization using mock or authorized data
- Confidence rings
- Calibration routine
- Known test transmitter mode
- Do not include instructions for tracking unauthorized people or third-party devices

6. Mapping and Visualization
Include:
- Local test range map
- Own-drone marker
- Own-controller marker
- Public aviation overlays where lawful
- Geofenced lab boundary
- Signal heatmap
- RF event timeline
- Detection trail replay
- Exportable report map

7. Drone Protocol Awareness
Include only safe, high-level classification:
- DJI-like control link category
- Wi-Fi drone category
- Bluetooth Remote ID category
- Analog FPV category
- Digital FPV category
- Generic telemetry category
- Unknown emitter category

Do not include exploit details, private protocol reverse engineering steps, encryption bypass, or unauthorized decoding.

8. Red-Team Validation Tools
Include defensive test features:
- Detection coverage test
- Blind spot test using owned drone
- Antenna placement test
- Alert latency test
- False-positive test
- Known signal replay test
- Multi-SDR comparison
- Operator workflow test
- Evidence collection test
- Report generation test
- Compliance checklist

9. Machine Learning / Classification
Include:
- Dataset labeling
- Feature extraction from lawful IQ captures
- Spectrogram generation
- Classifier training with legal datasets
- Confidence scores
- Unknown-signal bucket
- Human review queue
- Model drift monitoring
- False positive / false negative metrics
- Mock dataset generator

10. Alerting and Reporting
Include:
- Local-only alerts
- Detection severity
- Confidence level
- Time, frequency, bandwidth, signal strength
- Device used
- Map snapshot
- Evidence hash
- Export to CSV/JSON/PDF
- Chain-of-custody style notes for authorized testing

11. Safety, Legal, and Compliance Controls
Include:
- Receive-only default
- No jamming
- No spoofing
- No hijacking
- No unauthorized tracking
- No private communication decoding
- Lab-mode banner
- Consent checklist
- Test authorization record
- Data retention controls
- Privacy redaction
- Audit log

12. Restricted Feature Handling
For each risky feature, create a table with:
- Feature name
- Status: ALLOWED / RESTRICTED / LAB-SAFE ONLY
- Why it may be risky
- Safe alternative
- Mock-data implementation idea

Examples:
- Drone takeover: RESTRICTED. Safe alternative: simulate takeover attempts with mock events only.
- Jamming detection: ALLOWED as passive detection only. Restricted: transmitting jamming signals.
- Pilot location: LAB-SAFE ONLY when using owned drone/controller or legally broadcast Remote ID.
- Protocol decoding: LAB-SAFE ONLY for owned devices, public broadcasts, or mock captures. No encryption bypass.
- Counter-drone response: RESTRICTED. Safe alternative: alerting, reporting, and safety-zone notification.

13. Output Format
Return the answer as:
- A master feature table
- A red-team validation checklist
- A safe system architecture
- A mock-data testing plan
- A list of restricted items with safer replacements
- A development roadmap split into Phase 1, Phase 2, and Phase 3

Keep the whole design focused on defensive detection, lawful research, education, and controlled lab validation.