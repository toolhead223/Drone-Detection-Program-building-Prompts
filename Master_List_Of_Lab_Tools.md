Below is a master list of lab tools with real TX/RX paths for your dual-Pluto / SDR radar and RF research app. This version is framed so the tools can start with simulation/mock data, then unlock real RX/TX only after a lab-mode legal/safety checklist is accepted.

Master Prompt: Lab Tools With Real TX/RX Paths
You are helping me build an ethical SDR lab research application for defensive RF research, radar experiments, drone-detection validation, signal analysis, and hardware learning.

Context:
This project is for legal research, education, and controlled lab testing only. The app may support real SDR RX/TX paths only when used with hardware I own, antennas/dummy loads I control, lab-generated signals, shielded or low-power testing where appropriate, owned drones/controllers, public/authorized broadcasts, lawful captures, or simulated/mock data.

My hardware may include:
- 2x ADALM-Pluto / HamGeek AD9363 SDRs
- HackRF H4M / PortaPack
- 2x RTL-SDR v5 receivers
- Directional antennas
- Dummy loads
- Attenuators
- Splitters/couplers
- External reference clock / sync hardware if available
- GPS receiver
- Windows/Linux workstation
- Optional Jetson/mini-PC

Important safety behavior:
If any requested feature sounds unsafe, illegal, offensive, privacy-invasive, or dual-use, do not stop the whole answer. Mark that feature as RESTRICTED, explain why at a high level, and give a safe lab-only, defensive, simulated, or mock-data alternative instead.

Hard boundaries:
Do not provide tools or steps for:
- Jamming
- Spoofing real systems
- Hijacking drones or radios
- Deauth attacks
- Unauthorized interception
- Decoding private communications
- Bypassing encryption
- Tracking people or third-party devices
- Cellular exploitation
- Malware, evasion, stealth, or persistence
- Transmitting on restricted bands without authorization
- Any counter-drone attack action

TX/RX rule:
Every tool must have a mode field:
- SIM_ONLY
- RX_ONLY
- TX_LAB_ONLY
- TX_RX_LAB_ONLY
- RESTRICTED

Real TX/RX tools must require:
- Lab-mode enabled
- User owns/controls target hardware
- Correct band/frequency legal check
- TX power limit check
- Antenna/dummy-load check
- Attenuator/shielding warning if applicable
- No third-party target warning
- Logging enabled
- Emergency stop button
- Confirmation before TX starts

Task:
Create a master list of lab tools with real TX/RX paths for this SDR research app.

For each tool include:
- Tool name
- Purpose
- Mode: SIM_ONLY / RX_ONLY / TX_LAB_ONLY / TX_RX_LAB_ONLY / RESTRICTED
- Supported hardware
- Real RX path
- Real TX path, if allowed
- Sim/mock-data path
- Safety checklist required
- Legal warning
- Inputs
- Outputs
- UI panels
- Development priority
- Notes
Master List of SDR Lab Tools With Real TX/RX Paths
1. Dual-Pluto Device Manager
Item	Details
Mode	RX_ONLY / TX_RX_LAB_ONLY depending on selected tool
Purpose	Detect, configure, and manage both Pluto SDRs
Hardware	2x Pluto/HamGeek AD9363
RX path	Enumerate IP/USB devices, validate RX channels, read sample stream
TX path	Only exposes TX after lab-mode unlock
Sim path	Fake two-Pluto device backend
Outputs	Device list, IPs, sample rates, LO settings, gain state, firmware info
Safety	Blocks TX until global safety gate is accepted
Priority	Phase 1

Needed features:

- Detect Pluto #1 and Pluto #2
- Assign/verify IPs, for example 192.168.2.1 and 192.168.2.11
- Save named hardware profiles
- RX channel test
- TX channel test into dummy load only
- Temperature/status warnings
- Sample-rate validation
- LO/frequency range guardrails
- Gain-range validation
- “TX disabled” global kill switch
2. Lab Safety Gate / TX Unlock System
Item	Details
Mode	Required for all TX tools
Purpose	Prevent accidental unsafe transmissions
Hardware	All TX-capable SDRs
RX path	Not applicable
TX path	Unlocks only after checklist
Sim path	Always available
Outputs	Signed local session log
Safety	Mandatory
Priority	Phase 1

Checklist items:

- I own or have permission to test the target equipment.
- I am operating in a legal band or inside a shielded/lab setup.
- TX power is minimized.
- Dummy load, attenuator, or controlled antenna setup is connected where appropriate.
- I am not jamming, spoofing, hijacking, or interfering with real systems.
- I am not decoding private communications.
- I understand this is for lab/education/defensive research.
- Logging is enabled.
- Emergency stop is visible.
3. Dual-Pluto RX Spectrum Analyzer
Item	Details
Mode	RX_ONLY
Purpose	View spectrum from both Plutos at once
Hardware	2x Pluto, optional RTL-SDR/HackRF
RX path	Real-time IQ receive from both Plutos
TX path	None
Sim path	Generated IQ/noise/test carriers
Outputs	FFT, waterfall, signal list, noise floor
Safety	RX-only notice
Priority	Phase 1

Features:

- Dual waterfall
- Dual FFT
- Frequency offset comparison
- Noise floor tracking
- Peak detection
- Signal bandwidth estimate
- Gain adjustment
- IQ recording
- Replay mode
4. Dual-Pluto Clock / Coherence Check Tool
Item	Details
Mode	RX_ONLY / TX_RX_LAB_ONLY
Purpose	Check whether two Plutos are frequency/phase stable enough for radar work
Hardware	2x Pluto, splitter/coupler, optional reference clock
RX path	Both Plutos receive same known signal
TX path	Optional lab test tone into splitter/dummy load
Sim path	Simulated clock drift and phase offset
Outputs	Frequency offset, phase drift, coherence score
Safety	TX only into dummy load or controlled low-power lab path
Priority	Phase 1

Features:

- Shared-signal phase comparison
- Frequency offset estimate
- Sample timing drift estimate
- Phase drift graph
- Coherence score
- Calibration save/load
- External reference status
5. Single-Pluto FMCW Radar Lab
Item	Details
Mode	TX_RX_LAB_ONLY
Purpose	Basic FMCW radar experiments with one Pluto
Hardware	1x Pluto with TX/RX antennas or cabled test setup
RX path	Receive reflected or looped-back chirp
TX path	Low-power chirp waveform
Sim path	Simulated targets/range returns
Outputs	Range plot, beat frequency, target estimate
Safety	Lab-mode required
Priority	Phase 2

Allowed use:

- Bench testing
- Own property/lab
- Low-power controlled experiments
- Dummy-load/coupler testing
- Simulated targets

Avoid:

- Aiming transmissions at public/unknown targets
- Restricted bands
- Excessive power
- Any harmful interference
6. Dual-Pluto Bistatic Radar Lab
Item	Details
Mode	TX_RX_LAB_ONLY
Purpose	One Pluto transmits, second Pluto receives surveillance channel
Hardware	2x Pluto
RX path	Pluto #2 receives reflections or lab loopback
TX path	Pluto #1 transmits lab waveform
Sim path	Simulated bistatic target returns
Outputs	Range estimate, detection plot, SNR, correlation
Safety	Lab-mode required
Priority	Phase 2

Features:

- TX Pluto selection
- RX Pluto selection
- Chirp/pulse waveform selection
- Matched filter
- Cross-correlation
- Range bin display
- Target simulator
- Replay recorded IQ
7. Passive Radar Receiver
Item	Details
Mode	RX_ONLY
Purpose	Use existing broadcast illuminators for passive radar experiments
Hardware	2x Pluto, RTL-SDRs, HackRF
RX path	Reference channel + surveillance channel
TX path	None
Sim path	Simulated reference/surveillance IQ
Outputs	Cross-ambiguity plot, range-Doppler style display
Safety	RX-only
Priority	Phase 2

Features:

- Reference receiver
- Surveillance receiver
- FM/TV-like illuminator selection where legal to receive
- Cross-correlation
- Doppler estimate
- Clutter suppression
- Replay mode

This is one of the safest radar directions because it is receive-only.

8. Range-Doppler Processor
Item	Details
Mode	SIM_ONLY / RX_ONLY / TX_RX_LAB_ONLY
Purpose	Process radar captures into range-Doppler maps
Hardware	Pluto, HackRF, RTL-SDR for RX-only datasets
RX path	Real IQ capture import/live receive
TX path	None directly; uses captures from radar tools
Sim path	Simulated moving targets
Outputs	Range-Doppler heatmap
Safety	Depends on source data
Priority	Phase 2

Features:

- Range FFT
- Doppler FFT
- Windowing
- Clutter removal
- CFAR-style detection
- Target tracks
- Snapshot export
9. CFAR Detection Lab
Item	Details
Mode	SIM_ONLY / RX_ONLY
Purpose	Tune detection thresholds safely
Hardware	Any IQ source
RX path	Recorded/live RX data
TX path	None
Sim path	Synthetic targets/noise/clutter
Outputs	Detection boxes, threshold curves, false alarm rate
Safety	Safe analysis-only
Priority	Phase 2

Features:

- CA-CFAR
- OS-CFAR concept mode
- Threshold slider
- False-positive counter
- Detection confidence
- Noise/clutter model
10. AoA / Direction-Finding Lab
Item	Details
Mode	RX_ONLY / TX_LAB_ONLY for owned test beacon
Purpose	Direction finding using multiple receivers or directional antennas
Hardware	2x Pluto, RTL-SDRs, directional antennas
RX path	Receive owned test transmitter or authorized signal
TX path	Optional owned low-power test beacon
Sim path	Simulated bearings
Outputs	Bearing estimate, confidence cone
Safety	No unauthorized tracking
Priority	Phase 2

Safe scope:

- Own test transmitter
- Own drone/controller
- Mock source
- Lab beacon
- Directional antenna training

Restricted scope:

- Tracking unknown people/devices
- Locating third-party controllers
- Mapping private devices without authorization
11. SDR Test Beacon Generator
Item	Details
Mode	TX_LAB_ONLY
Purpose	Generate simple legal lab test signals
Hardware	Pluto/HackRF
RX path	Optional monitor receiver
TX path	Low-power tone/chirp/packet-like mock signal
Sim path	Signal generated in software only
Outputs	Known signal for testing detectors
Safety	Lab-mode required
Priority	Phase 1

Allowed waveforms:

- CW test tone into dummy load
- Low-power lab chirp
- Mock beacon
- BPSK/QPSK educational waveform into controlled setup
- Pulse train for timing tests

Not allowed:

- Impersonating real services
- Spoofing real protocols
- Jamming
- Malicious packet injection
12. IQ Recorder and Replay Tool
Item	Details
Mode	RX_ONLY / SIM_ONLY
Purpose	Record and replay lawful IQ captures
Hardware	Any SDR
RX path	Live IQ recording
TX path	Replay to processing pipeline only, not over RF by default
Sim path	Generated IQ files
Outputs	IQ files, metadata, annotations
Safety	No private communication decoding
Priority	Phase 1

Features:

- Record IQ
- Tag frequency/sample rate/gain/device
- Add legal/authorization notes
- Replay into analysis tools
- Dataset labeling
- Hash files for evidence integrity

Optional TX replay should be marked:

TX replay over RF: LAB-SAFE ONLY
Requires dummy load/shielded setup/legal band check.
13. Drone Remote ID Monitor
Item	Details
Mode	RX_ONLY
Purpose	Receive legally broadcast Remote ID messages
Hardware	Wi-Fi/Bluetooth adapter, SDR only where appropriate
RX path	Receive public/legal broadcast messages
TX path	None
Sim path	Mock Remote ID messages
Outputs	Drone ID, position if legally broadcast, timestamp
Safety	Privacy warnings
Priority	Phase 2

Restrictions:

- Do not track pilots outside authorized/legal context.
- Do not bypass encryption.
- Do not decode private links.

Safe features:

- Mock Remote ID generator
- Parser validation
- Authorized test drone display
- Privacy redaction
14. Drone RF Presence Classifier
Item	Details
Mode	RX_ONLY / SIM_ONLY
Purpose	Classify drone-like RF activity at a high level
Hardware	Pluto, HackRF, RTL-SDR
RX path	Spectrum/IQ receive
TX path	None
Sim path	Synthetic RF patterns
Outputs	Drone-like / unknown / benign classification
Safety	No protocol exploitation
Priority	Phase 2

Safe categories:

- Wi-Fi-like drone activity
- Bluetooth Remote ID-like activity
- Analog FPV-like activity
- Digital FPV-like activity
- Generic telemetry-like activity
- Unknown emitter
- Benign local RF

Avoid:

- Private protocol cracking
- Encryption bypass
- Control link exploitation
15. Authorized Own-Drone Test Range Tool
Item	Details
Mode	RX_ONLY / TX_RX_LAB_ONLY depending on test
Purpose	Validate detection against your own drone/controller
Hardware	Own drone/controller + SDRs
RX path	Monitor legal RF emissions / Remote ID
TX path	Only lab test beacons, not interference
Sim path	Mock drone flight path
Outputs	Detection range, alert latency, confidence
Safety	Own device/permission required
Priority	Phase 2

Features:

- Own drone profile
- Authorized flight window
- Test boundary
- Detection event log
- Signal strength vs distance
- Alert latency
- False-positive notes
16. Antenna Placement and Coverage Mapper
Item	Details
Mode	RX_ONLY / TX_LAB_ONLY for owned beacon
Purpose	Find best antenna placement
Hardware	SDRs, directional antennas, GPS
RX path	Measure test beacon or authorized signal strength
TX path	Optional owned low-power beacon
Sim path	Simulated RF coverage
Outputs	Coverage heatmap
Safety	No unauthorized tracking
Priority	Phase 2

Features:

- Walk-test mode
- Signal heatmap
- Antenna direction notes
- Coverage holes
- Sensor placement recommendation
17. Multi-SDR Time Sync Monitor
Item	Details
Mode	RX_ONLY
Purpose	Check time alignment between receivers
Hardware	2x Pluto, RTL-SDRs, GPS/reference clock
RX path	Shared pulse/test signal receive
TX path	Optional external lab pulse source only
Sim path	Simulated timing offsets
Outputs	Sample offset, drift, correction estimate
Safety	RX-only unless using authorized lab source
Priority	Phase 2

Features:

- Sample offset estimate
- Drift graph
- Correction coefficient
- Sync quality indicator
- Save calibration profile
18. Signal Generator Sandbox
Item	Details
Mode	SIM_ONLY / TX_LAB_ONLY
Purpose	Create safe educational waveforms
Hardware	Pluto/HackRF for TX after unlock
RX path	Optional monitor receiver
TX path	Controlled lab signal output
Sim path	Always available
Outputs	IQ waveform, optional RF output
Safety	TX lab gate required
Priority	Phase 1

Allowed waveform types:

- Tone
- Chirp
- Pulse
- AM/FM educational waveform
- BPSK/QPSK lab waveform
- OFDM-like mock signal
- Noise source into dummy load only

Restricted waveform types:

- Real protocol impersonation
- GNSS spoofing
- Cellular spoofing
- Wi-Fi deauth
- Remote-control spoofing
- Jamming
19. Legal Band / Frequency Guard Tool
Item	Details
Mode	Required for TX
Purpose	Prevent unsafe or illegal TX settings
Hardware	All TX-capable SDRs
RX path	None
TX path	Validates before TX
Sim path	Test validation logic
Outputs	Pass/fail warning
Safety	Mandatory
Priority	Phase 1

Checks:

- Frequency range
- Band category
- Power limit reminder
- Antenna/dummy-load state
- User authorization note
- Region profile
- Restricted band warning
- “RX-only recommended” warning
20. TX Power and Attenuation Calculator
Item	Details
Mode	SIM_ONLY / TX_LAB_ONLY helper
Purpose	Estimate safe bench-test signal levels
Hardware	Pluto/HackRF, attenuators, couplers
RX path	Optional measured RX power
TX path	Helps configure low TX levels
Sim path	Calculator only
Outputs	Estimated dBm at receiver
Safety	Prevent overpowering RX inputs/interference
Priority	Phase 1

Inputs:

- SDR TX level
- Cable loss
- Attenuator value
- Coupler loss
- Antenna gain
- Distance if over-air
- RX max safe input
21. Dummy Load / Cable Loopback Test Tool
Item	Details
Mode	TX_RX_LAB_ONLY
Purpose	Safely test TX/RX without radiating
Hardware	Pluto/HackRF, attenuator, dummy load/cable
RX path	Receive through attenuated cable/coupler
TX path	Low-power test signal
Sim path	Simulated loopback
Outputs	Loopback SNR, frequency offset, delay
Safety	Requires attenuation warning
Priority	Phase 1

Features:

- Cable loopback test
- RX saturation warning
- Delay estimate
- Frequency offset estimate
- Gain sanity check
22. Hardware Preset Manager
Item	Details
Mode	All
Purpose	Store safe known-good hardware configs
Hardware	All SDRs
RX path	Loads RX presets
TX path	Loads TX presets only after safety gate
Sim path	Mock hardware profiles
Outputs	Saved profiles
Safety	Prevent bad settings
Priority	Phase 1

Preset examples:

- Pluto RX-only scanner
- Pluto cable-loopback TX/RX
- Dual-Pluto passive radar
- Dual-Pluto FMCW lab
- RTL-SDR ADS-B receive
- HackRF RX spectrum monitor
- HackRF/Pluto lab beacon into dummy load
23. ADS-B Public Aviation Receiver
Item	Details
Mode	RX_ONLY
Purpose	Receive public aircraft broadcasts
Hardware	RTL-SDR, HackRF, Pluto
RX path	ADS-B receive
TX path	None
Sim path	Mock aircraft data
Outputs	Aircraft map, altitude, callsign where broadcast
Safety	RX-only
Priority	Phase 2

This is a good blue-team situational-awareness module.

24. NOAA / Weather Satellite Receiver
Item	Details
Mode	RX_ONLY
Purpose	Receive public weather satellite signals where legal
Hardware	RTL-SDR, HackRF, Pluto
RX path	Public satellite RX
TX path	None
Sim path	Sample files
Outputs	Images/telemetry depending on signal
Safety	RX-only
Priority	Phase 3
25. Spectrum Baseline and Anomaly Detector
Item	Details
Mode	RX_ONLY
Purpose	Learn normal RF environment and detect anomalies
Hardware	Any SDR
RX path	Continuous spectrum monitoring
TX path	None
Sim path	Synthetic baseline/anomaly data
Outputs	Anomaly events
Safety	RX-only
Priority	Phase 2

Features:

- Noise floor baseline
- Known signal allowlist
- New-emitter detection
- Time-of-day comparison
- Alert threshold
- Long-term RF history
26. RF Event Logger
Item	Details
Mode	All
Purpose	Log every detection/test/transmission
Hardware	All
RX path	Logs RX events
TX path	Logs TX events and safety confirmations
Sim path	Logs simulated events
Outputs	JSON/CSV/PDF
Safety	Required for TX
Priority	Phase 1

Event fields:

- Timestamp
- Tool name
- Mode
- Device
- Frequency
- Sample rate
- Bandwidth
- Gain
- TX enabled true/false
- Safety checklist hash
- Operator note
- File references
27. Emergency TX Stop / RF Kill Switch
Item	Details
Mode	Required for TX tools
Purpose	Immediately stop all transmissions
Hardware	Pluto/HackRF
RX path	Continues or stops depending on setting
TX path	Forces TX off
Sim path	Simulated stop
Outputs	Stop event log
Safety	Mandatory
Priority	Phase 1

Features:

- Big visible STOP TX button
- Keyboard shortcut
- Timeout auto-stop
- Max TX duration limit
- Watchdog if UI freezes
- Disable TX on app exit
28. Drone Detection Blue-Team Dashboard
Item	Details
Mode	RX_ONLY / SIM_ONLY
Purpose	Defensive drone/RF situational awareness
Hardware	SDRs, GPS, optional Remote ID receiver
RX path	Spectrum, Remote ID, lawful public broadcasts
TX path	None
Sim path	Mock detections
Outputs	Alerts, map, timeline
Safety	No interference
Priority	Phase 2

Features:

- Detection queue
- Confidence score
- Remote ID display where legal
- RF signal category
- Map marker
- Evidence packet
- Incident notes
29. Red-Team Validation Dashboard
Item	Details
Mode	RX_ONLY / TX_LAB_ONLY / SIM_ONLY
Purpose	Test whether your detection app catches controlled lab events
Hardware	Own SDRs, own drone/controller, test beacon
RX path	Detection sensors
TX path	Lab test beacon only
Sim path	Simulated drone events
Outputs	Coverage score, missed detections, latency
Safety	Lab-mode required for TX
Priority	Phase 2

Tests:

- Detection latency
- Blind spot
- False positive
- False negative
- Own-drone detection
- Remote ID mock detection
- Test beacon detection
- Report export
30. Restricted Feature Substitution Engine
Item	Details
Mode	Safety tool
Purpose	Replace unsafe requested features with safe alternatives
Hardware	None
RX path	None
TX path	Blocks unsafe TX
Sim path	Suggests mock-data substitute
Outputs	Allowed/restricted decision
Safety	Mandatory
Priority	Phase 1

Examples:

Requested Feature	Status	Safe Replacement
Drone takeover	RESTRICTED	Mock takeover event simulator
Jamming	RESTRICTED	Passive jamming detection alert
Spoofing Remote ID	RESTRICTED	Mock Remote ID simulator inside app only
Pilot tracking	LAB-SAFE ONLY	Own-controller test marker or legally broadcast data
Cellular spoofing	RESTRICTED	Offline mock cellular dataset
GPS spoofing	RESTRICTED	Simulated GPS anomaly detector
Private protocol decoding	RESTRICTED	High-level signal classification only
Replay attack	RESTRICTED	Replay IQ into software pipeline only, not RF
Best Development Phases
Phase 1 — Foundation
- Dual-Pluto Device Manager
- Lab Safety Gate
- Emergency TX Stop
- Legal Band Guard
- Hardware Preset Manager
- RX Spectrum Analyzer
- IQ Recorder/Replay
- Signal Generator Sandbox
- Dummy Load / Cable Loopback Tool
- TX Power and Attenuation Calculator
Phase 2 — Radar and Drone Detection
- Dual-Pluto Clock/Coherence Check
- Single-Pluto FMCW Radar Lab
- Dual-Pluto Bistatic Radar Lab
- Passive Radar Receiver
- Range-Doppler Processor
- CFAR Detection Lab
- AoA / Direction-Finding Lab
- Drone RF Presence Classifier
- Drone Detection Blue-Team Dashboard
- Red-Team Validation Dashboard
Phase 3 — Advanced Analytics
- ML Classifier Training
- Spectrum Baseline/Anomaly Detector
- Coverage Mapper
- Multi-SDR Time Sync Monitor
- Remote ID Monitor
- ADS-B Receiver
- NOAA/Weather Satellite Receiver
- SOC/SIEM Export
- Evidence Report Generator
Safe Real TX/RX Tool Categories
Generally allowed with lab checklist
- Cable loopback TX/RX
- Dummy-load TX
- Low-power lab beacon
- Own-device radar test
- Own-drone detection validation
- Chirp/tone/pulse generation in legal lab setup
- Educational modulation demos
- RF hardware calibration
RX-only safest tools
- Spectrum analyzer
- Waterfall
- ADS-B receiver
- Remote ID monitor where legal
- Passive radar
- IQ recorder
- Signal classifier
- Baseline anomaly detector
- Direction finding for authorized test emitters
Keep simulated/mock-only
- Drone takeover scenarios
- Spoofing scenarios
- Jamming scenarios
- Cellular attack scenarios
- GNSS spoofing scenarios
- Remote ID spoofing scenarios
- Unauthorized pilot/device tracking
- Protocol exploitation
Copy/Paste Short Prompt
Create a master list of SDR lab tools for my dual-Pluto / HackRF / RTL-SDR research app. The app should support simulated data first, then real RX/TX only when lab-mode safety/legal checks are accepted.

Use these modes for every tool:
SIM_ONLY, RX_ONLY, TX_LAB_ONLY, TX_RX_LAB_ONLY, or RESTRICTED.

For every tool include:
- Tool name
- Purpose
- Mode
- Supported hardware
- Real RX path
- Real TX path if allowed
- Sim/mock-data path
- Required safety checklist
- Legal warning
- Inputs
- Outputs
- UI panels
- Development priority
- Notes

Allowed:
- Defensive RF research
- Legal passive monitoring
- Owned hardware
- Owned drones/controllers
- Dummy loads
- Attenuators
- Shielded/lab setups
- Low-power legal test signals
- Simulated/mock data
- Radar experiments in controlled conditions
- RX-only detection and visualization

Do not provide:
- Jamming
- Spoofing real systems
- Drone takeover
- Hijacking
- Deauth
- Encryption bypass
- Unauthorized interception
- Unauthorized tracking
- Cellular exploitation
- Malware/evasion
- Any counter-drone attack action

If any feature sounds unsafe or dual-use, do not stop the whole answer. Mark it as RESTRICTED, explain why at a high level, and give a safe lab-only, defensive, simulated, or mock-data alternative instead.

Organize the result into:
1. Safety gate and TX unlock tools
2. SDR hardware/device tools
3. Dual-Pluto radar tools
4. Passive radar tools
5. Drone detection tools
6. Direction-finding tools
7. Signal-generation lab tools
8. IQ recording/replay tools
9. ML/classification tools
10. Mapping/reporting tools
11. Restricted tools with safe replacements
12. Phase 1/2/3 roadmap

This wording should let the model build out real RX/TX architecture while keeping anything risky forced into lab-only, RX-only, or mock-data mode.