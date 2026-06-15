Your main radar-capable hardware stack is:

2× HamGeek Pluto SDRs, AD9363, expanded to ~6 GHz
1× HackRF H4M with PortaPack
2× RTL-SDR v5 receivers
Laptop running MATLAB / Python / SDRAngel / GNU Radio
Best radar projects using MATLAB + Python + your SDRs
Level	Project	Best SDR roles	MATLAB use	Python use
1	TX/RX loopback bench test	Pluto TX → attenuators → Pluto RX	IQ capture, FFT, delay	pyadi-iio capture, plots
1	CW Doppler motion radar	Pluto TX, Pluto RX, HackRF as monitor	Doppler FFT	Live waterfall/speed estimate
1	HackRF signal monitor for Pluto radar	Pluto TX/RX + HackRF watching RF leakage	Verify waveform	Spectrum monitor
1	PortaPack field radar helper	HackRF H4M portable spectrum checker	N/A	Field scouting
2	FMCW range radar	Pluto TX chirp, Pluto RX capture	Dechirp/range FFT	NumPy/SciPy processing
2	Range-Doppler radar	Pluto TX/RX pair	Range-Doppler heatmap	PyQtGraph live display
2	Two-RX passive radar	Pluto RX reference + Pluto RX surveillance	Cross-correlation	Cross-ambiguity processing
2	HackRF as external test transmitter	HackRF TX test signal, 2× Pluto RX	Phase comparison	AoA/phase testing
3	Phase stability test	2× Pluto RX, shared clock, HackRF signal source	Phase drift plots	Long-term drift logger
3	AoA direction finding bench	HackRF TX beacon, 2× Pluto RX	Phase/AoA math	Live angle estimator
3	Bistatic radar	Pluto TX, Pluto RX, HackRF monitor	Range/Doppler	Calibration + visualization
4	Multistatic/MIMO-style test	2× Pluto TX/RX, HackRF monitor	Hard calibration	Hard calibration
4	Drone/moving-object radar research UI	Pluto radar + HackRF/RTL monitors	detection algorithms	live GUI/map
Where the HackRF H4M fits best

The HackRF is not as good as the Plutos for coherent radar receive, because it is half-duplex and normally has looser timing/coherence. But it is very useful as a support SDR.

Best HackRF roles
HackRF role	Why it helps
Portable spectrum scout	Use PortaPack to check if your radar band is clean before running tests
Independent RF monitor	Watch your Pluto TX leakage, harmonics, and occupied bandwidth
Simple test transmitter	Generate a known signal for two-Pluto RX phase/AoA testing
Calibration beacon	Put HackRF at a known location and use the Plutos to estimate angle/phase
Passive radar illuminator checker	Find strong FM/TV/cellular/Wi-Fi signals before recording
Interference detector	Check if bad results are from outside RF noise
Field tool	PortaPack makes it useful away from the laptop
Best project order with all your hardware
1. Pluto-to-Pluto loopback test
Pluto #1 TX → 40–60 dB attenuators → DC block → Pluto #2 RX
HackRF/PortaPack nearby watching spectrum

Goal: verify safe TX/RX levels, waveform shape, and sample capture.

Use MATLAB or Python to plot:

time-domain IQ
FFT spectrum
waterfall
received power
delay/correlation peak

This is the first project I’d do.

2. CW Doppler motion radar
Pluto #1 TX → TX antenna
Pluto #2 RX → RX antenna
HackRF H4M → monitor the transmitted signal

Transmit a steady carrier or tone. Moving objects create Doppler shift.

Detect:

walking person
fan blade
car passing
rotating wheel
swinging metal plate

This is the easiest “real radar” project.

Output:

Doppler waterfall
estimated radial speed
motion/no-motion alert
3. FMCW range radar
Pluto #1 TX → chirp waveform → TX antenna
Pluto #2 RX → RX antenna
HackRF → spectrum monitor / sanity check

Processing:

generate chirp
receive IQ
dechirp or correlate
range FFT
plot range bins

In MATLAB this is easier to prototype. In Python it is better for building your final app.

Important limitation: Pluto bandwidth limits range resolution. It can teach radar concepts well, but do not expect automotive-radar-level precision.

4. Range-Doppler radar

After range works, stack repeated chirps:

chirp 1 → range FFT
chirp 2 → range FFT
chirp 3 → range FFT
...
Doppler FFT across chirps

Output:

range-Doppler heatmap
moving target peaks
clutter rejection
CFAR-style thresholding

This is one of the best MATLAB projects for your hardware.

5. Two-Pluto passive radar
Pluto #1 RX → reference antenna aimed at FM/TV/cellular source
Pluto #2 RX → surveillance antenna aimed at target area
HackRF/PortaPack → find strong illuminators first

Processing:

reference IQ
surveillance IQ
cross-correlation / cross-ambiguity
delay-Doppler map

The HackRF is useful here for scouting the RF environment before you commit the Plutos to recording.

6. Phase stability test using HackRF as beacon
HackRF TX → low-power test signal / dummy-load leakage / known antenna location

Pluto #1 RX → antenna 1
Pluto #2 RX → antenna 2
Both Plutos → shared 40 MHz CLK IN if possible

Measure:

phase difference over time
frequency offset
phase drift
phase jumps
effect of shared clock vs no shared clock

This is a required stepping stone before serious AoA.

7. AoA direction-finding experiment
HackRF TX beacon at known location

Pluto #1 RX antenna ─ matched cable
Pluto #2 RX antenna ─ matched cable

Both Plutos share clock

You estimate signal direction from phase difference.

For best results:

identical antennas
equal-length cables
rigid antenna mount
known antenna spacing
shared reference clock
calibration run first

This is one of the best uses of 2× Plutos + HackRF together.

8. Bistatic radar
Pluto #1 TX → TX antenna
Pluto #2 RX → RX antenna, separated from TX
HackRF → independent monitor

This lets you test how different TX/RX geometry affects moving target detection.

Good for learning:

baseline geometry
direct-path leakage
multipath
range ambiguity
Doppler signatures
Best division: MATLAB vs Python
Task	Better in MATLAB	Better in Python
Fast radar algorithm prototyping	Yes	Good
Chirp/range-Doppler math	Yes	Good
Matrix-heavy testing	Yes	Good
Live GUI app	Okay	Better
Hardware automation	Okay	Better
Long recordings	Okay	Better
Real-time dashboard	Possible	Better
Final custom SDR app	Less ideal	Better
Best starter roadmap

I’d build in this order:

Pluto loopback TX/RX test
HackRF/PortaPack spectrum monitor workflow
CW Doppler radar
FMCW range radar
Range-Doppler heatmap
Two-Pluto phase stability test
HackRF beacon + two-Pluto AoA
Passive radar
Bistatic radar
Live Python radar GUI

The strongest combo you have is:

Pluto #1 = radar TX
Pluto #2 = radar RX / second RX
HackRF H4M = portable signal source or spectrum monitor
RTL-SDRs = extra passive monitoring receivers

For serious coherent radar, the two Plutos should be the main radar pair. The HackRF is best as the helper/test/monitor SDR, not the primary precision receiver.