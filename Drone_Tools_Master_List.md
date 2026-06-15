Master List of Drone Detection / Security System Features
Feature	Description	Found In

Drone detection	Detects nearby drones operating in the area.
	DJI Aeroscope, SDR Family Drone Detector, TTSKC01, SDR tools
DJI drone detection	Detects DJI drones specifically.	

DJI Aeroscope, SDR Family Drone Detector, TTSKC01

Non-DJI drone detection	Detects drones from brands besides DJI, such as Autel and Parrot.	
TTSKC01 O4 protocol support	Supports detection of DJI O4-based drones.	

SDR Family Drone Detector

Specific DJI model support	Supports drones such as Mavic II, Air 2S, and Mini 3 Pro.	

SDR Family Drone Detector
Remote ID signal detection	Detects or decodes Remote ID broadcasts from drones.	

SDR tools
Unencrypted broadcast decoding	Can analyze drone signals that are publicly broadcast and not encrypted.	SDR tools
Encrypted broadcast decoding
Drone location tracking	Shows the drone’s position.	DJI Aeroscope, SDR Family Drone Detector, TTSKC01
Pilot / operator location tracking	Shows or estimates the location of the drone operator/controller.	DJI Aeroscope, TTSKC01, SDR tools
Flight path tracking	Displays the drone’s route or movement history.	TTSKC01
Detailed flight data display	Shows telemetry or flight-related information.	DJI Aeroscope
Position accuracy under 5 meters	Provides high-accuracy drone positioning.	SDR Family Drone Detector
Detection range up to 3 km	Detects supported drones up to approximately 3 kilometers away.	SDR Family Drone Detector
Detection range up to 5 km	Detects supported drones up to approximately 5 kilometers away.	DJI Aeroscope
Detection range up to 10 km	Detects supported drones up to approximately 10 kilometers away.	TTSKC01
Portable field use	Designed for mobile or on-site detection.	TTSKC01, SDR Family Drone Detector
Compact module format	Small detector module suitable for integration or portable setups.	SDR Family Drone Detector
Authority / professional use	Built for law enforcement, security, or institutional users.	DJI Aeroscope, TTSKC01
Multi-brand platform	Supports more than one drone manufacturer.	TTSKC01
SDR-based signal analysis	Uses software-defined radio hardware to inspect drone RF signals.	SDR tools
Research / reverse-engineering support	Useful for studying drone communication protocols in a legal lab setting.	SDR tools
Proprietary detection ecosystem	Uses a vendor-controlled system rather than open SDR methods.	

DJI Aeroscope
Map-style situational awareness	Implied ability to display drone/operator positions and flight paths for security monitoring.	DJI Aeroscope, TTSKC01
Counter-drone early warning	Alerts security teams that a drone is nearby before it reaches a protected area.	All listed systems
Clean Feature Categories
Detection Coverage

Drone detection, DJI detection, non-DJI detection, multi-brand detection, O4 protocol support, Remote ID detection.

Location Intelligence

Drone position, pilot/operator position, flight path, position accuracy, map-based tracking.

Range

3 km detection, 5 km detection, 10 km detection.

Data Display

Flight telemetry, detailed flight data, route history, operator location, drone ID/Remote ID data when available.

Hardware / Platform Type

Portable detector, compact module, proprietary system, SDR-based system.

Use Context

Professional security, law enforcement, site protection, research, protocol analysis, drone situational awareness.

### SDR Tool Implementation Notes

For the actual GNU Radio OOT module please use `gr-droneid-update-3.10` for GNU Radio 3.10 or `gr-droneid-update` for GNU Radio 3.8.