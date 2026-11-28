# Hybrid Twin Verification Lab

**Live demo:** https://rkrahulnitw-spec.github.io/hybrid-twin-verification-lab/

Interactive companion to the M.Tech technical seminar *"Verifying Cyber Vulnerabilities in Power Systems with Hybrid Digital Twin Testbeds: A Literature Review of Protocol Fuzzing and Cyber-Physical Impact Assessment"* (EE36089 Seminar and Technical Writing, Department of Electrical Engineering, NIT Warangal).

- Bijjala Preethi (25EEM3R13), guide: Prof. Sailaja Kumari M
- RK Rahul (25EEM3R15), guide: Prof. Altaf Q H Badar

## What the demo shows

A sample islandable 11 kV industrial feeder (50 Hz, 3 MW gas generator, IEC 61850 GOOSE breaker trip, Modbus relay settings) is tested in seven steps:

| Step | What you see |
|---|---|
| 1 The testbed | Hardware loop, digital twin, fuzzer and physical-state oracle, with the four questions R, E, C, D |
| 2 Live digital twin | Animated single-line diagram, physical vs twin values, gauges, two attack scenarios run in real time |
| 3 Calibrate the twin | Hardware vs twin response to a load step; twin trusted only if error e ≤ γ = 0.05 |
| 4 Fuzz campaign | Seeded GOOSE and Modbus mutations, each judged by Reachable, Exploitable, Control, Deviation |
| 5 Before vs after attack | Time replay of any case with the safety limits and an event log |
| 6 Mitigate and re-verify | GOOSE authentication, setting lock and load shedding; the same campaign is re-checked |
| 7 Verdict and papers | Repeated campaigns with a 95 % confidence interval, and where each idea comes from in the reviewed papers |

All data are synthetic and generated in the browser from a fixed random seed with simplified grid and relay models. No numbers in the demo are results from the reviewed papers, and nothing was run against real equipment.

## Works offline

The site registers a service worker. Open the link once with internet on a device; after that the demo and the seminar files open on that device without a connection (in Chrome or Edge you can also choose *Install app*). For a device that has never opened it, use `index.html` from this repository directly, which runs from a USB stick with no internet.

## Files

- `files/Seminar_Report_IEEE.pdf` – seminar report in IEEE format
- `files/Seminar_Presentation.pptx` – seminar slides
- `files/Overleaf_Project_Seminar_Report.zip` – LaTeX source of the report

The reviewed papers themselves are not included because they are copyrighted by their publishers; see the reference list in the report.
