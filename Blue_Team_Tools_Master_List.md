You are helping me design a blue-team drone detection and RF security monitoring toolkit.

Context:
I am building this for legal defense, education, research, facility security awareness, and controlled testing only. All testing is limited to owned hardware, public/authorized broadcasts, lab-generated signals, lawful IQ captures, mock data, owned drones/controllers, or environments where I have written permission to test.

Important safety rule:
If any requested feature sounds unsafe, illegal, offensive, privacy-invasive, or dual-use, do not stop the whole answer. Mark that feature as RESTRICTED, explain at a high level why it is risky, and give a safe defensive, lab-only, simulated, or mock-data alternative instead.

Hard boundaries:
Do not provide instructions, code, or steps for:
- Jamming, spoofing, deauthing, hijacking, or interfering with drones/controllers
- Bypassing encryption or access controls
- Decoding private communications without authorization

Allowed focus:
Help with defensive features such as:
- Drone detection
- RF monitoring
- Remote ID monitoring where legal
- Public broadcast parsing
- Signal visualization
- Alerting
- Incident logging
- Threat scoring
- Facility geofencing
- Chain-of-custody style evidence records
- Privacy controls
- SIEM/SOC integration
- Compliance reporting
- Mock-data testing
- Operator workflow design
- Sensor health monitoring
- Blue-team response playbooks

My hardware may include:
- HackRF One / HackRF H4M with PortaPack
- RTL-SDR v5 receivers
- ADALM-Pluto / HamGeek AD9363 SDRs
- Directional antennas
- GPS receiver
- Windows/Linux workstation
- Optional Jetson/mini-PC
- Owned drones/controllers for controlled validation

Task:
Create a master list of blue-team drone detection and RF security monitoring tools/features for a defensive application.

Organize the list into these sections:

1. Blue-Team Operations Dashboard
Include:
- Live RF spectrum view
- Waterfall display
- Active detection panel
- Facility map
- Sensor status
- Alert queue
- Incident timeline
- Legal/authorized-monitoring banner
- Operator notes
- Escalation status
- Evidence summary

2. Sensor and SDR Management
Include:
- SDR discovery
- Receiver-only enforcement
- Sensor uptime
- GPS lock status
- Clock/time sync status
- Antenna health
- Gain/sample-rate presets
- Noise floor baseline
- Calibration status
- IQ recording controls
- Lawful capture replay
- Sensor coverage map

3. RF Monitoring and Drone Presence Detection
Include:
- Band monitoring presets for legally observable signals
- Signal energy detection
- Burst detection
- Bandwidth estimation
- Signal strength trend tracking
- Unknown emitter detection
- Drone-like signal classification
- Confidence scoring
- False-positive suppression
- Known benign-device allowlist
- RF baseline comparison
- Alert threshold tuning

4. Remote ID / Authorized Broadcast Monitoring
Include:
- ASTM Remote ID monitoring where legal
- Bluetooth/Wi-Fi broadcast monitoring where legal
- Drone ID display when legally broadcast
- Drone position display when legally broadcast
- Operator/control-station data display only when legally broadcast and authorized
- Message validation
- Timestamp validation
- Signal strength logging
- Privacy warning labels
- Data retention controls
- Mock Remote ID simulator for testing

5. Facility Geofencing and Airspace Awareness
Include:
- Protected-site boundary
- Warning zones
- Critical zones
- No-observation privacy masks
- Authorized drone list
- Scheduled friendly-drone flights
- Public aviation overlays where lawful
- ADS-B overlay
- Terrain/building obstruction notes
- Detection coverage zones
- Blind spot indicators

6. Localization and Direction Finding
Include:
- RSSI-based direction estimate
- Directional antenna workflow
- Multi-sensor bearing comparison
- Heatmap from authorized data
- Confidence rings
- Calibration routine
- Known test transmitter mode
- Bearing history
- Sensor placement recommendations
- Do not include instructions for tracking unauthorized people or private devices

7. Threat Scoring and Classification
Include:
- Unknown drone-like RF activity
- Known Remote ID drone
- Authorized drone
- Unidentified RF emitter
- Analog FPV-like signal
- Digital FPV-like signal
- Wi-Fi drone-like activity
- Bluetooth Remote ID-like activity
- Control-link-like signal category
- Confidence score
- Severity level
- Recommended response

8. Blue-Team Incident Response Workflow
Include:
- Triage checklist
- Confirm detection
- Check authorized flight list
- Check Remote ID data
- Check camera/visual confirmation if available
- Notify security team
- Notify facility owner/operator
- Escalate to law enforcement only when appropriate
- Preserve evidence
- Avoid interference
- Document operator actions
- Close incident with resolution notes

9. Alerting and Notification System
Include:
- Local dashboard alerts
- Severity levels
- Confidence levels
- Frequency/band details
- Time and location
- Sensor source
- Map snapshot
- Incident ID
- Email/SMS/webhook alert options
- SIEM integration
- Alert deduplication
- Alert suppression rules
- Maintenance-mode alerts

10. Logging, Evidence, and Reporting
Include:
- Event timestamp
- Sensor ID
- Frequency range
- Signal strength
- Bandwidth estimate
- Classification
- Confidence score
- Remote ID data if legally received
- Map snapshot
- Operator notes
- Evidence hash
- IQ capture reference
- CSV/JSON/PDF export
- Chain-of-custody style notes
- Data retention policy
- Privacy redaction

11. SOC / SIEM / Security Integration
Include:
- Syslog export
- JSON webhook
- STIX/TAXII-style event formatting at a high level
- Splunk/Elastic/Sentinel-friendly logs
- Case management integration
- Incident ticket creation
- Role-based access
- Audit logging
- API access controls
- Offline/local-only mode

12. Machine Learning and Analytics
Include:
- Lawful IQ dataset labeling
- Spectrogram generation
- Feature extraction
- Classifier training with authorized datasets
- Unknown-signal bucket
- Human review queue
- Model drift monitoring
- False positive metrics
- False negative metrics
- Confidence calibration
- Mock-data generator
- Replay testing

13. Compliance, Privacy, and Legal Controls
Include:
- Receive-only default
- No jamming
- No spoofing
- No hijacking
- No unauthorized tracking
- No private communication decoding
- Consent/authorization record
- Legal monitoring zone
- Privacy redaction
- Data minimization
- Data retention limit
- Role-based access
- Audit trail
- Operator safety warnings

14. Blue-Team Validation Tests
Include:
- Sensor coverage test
- Alert latency test
- False-positive test
- False-negative test
- Authorized drone allowlist test
- Remote ID parser test with mock data
- Direction-finding calibration test
- Report export test
- SIEM export test
- Evidence integrity test
- Operator workflow test
- Maintenance failure test

15. Restricted Feature Handling
For each risky feature, create a table with:
- Feature name
- Status: ALLOWED / RESTRICTED / LAB-SAFE ONLY
- Why it may be risky
- Safe blue-team alternative
- Mock-data implementation idea

Examples:
- Drone takeover: RESTRICTED. Safe alternative: detect, alert, log, and report only.
- Jamming: RESTRICTED. Safe alternative: passive jamming-detection alerts without transmitting.
- Pilot location: LAB-SAFE ONLY when using owned drones/controllers or legally broadcast Remote ID.
- Protocol decoding: LAB-SAFE ONLY for owned devices, public broadcasts, lawful captures, or mock data. No encryption bypass.
- Counter-drone response: RESTRICTED. Safe alternative: escalation workflow, safety-zone notification, and evidence preservation.
- Tracking unknown devices: RESTRICTED unless authorized and legally broadcast. Safe alternative: anonymized RF event heatmap.

16. Output Format
Return the answer as:
- A master blue-team feature table
- A defensive system architecture
- A SOC/incident-response workflow
- A mock-data testing plan
- A sensor coverage checklist
- A restricted-features table with safe alternatives
- A development roadmap split into Phase 1, Phase 2, and Phase 3

Keep the design focused on lawful defensive monitoring, facility protection, privacy-respecting detection, operator safety, and evidence-quality reporting.