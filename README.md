# Village Water Digital Twin

Interactive 3D digital twin of a rural drinking-water scheme: borewell and pump, RCC overhead tank, village standposts, low-cost water-quality sensors, a solar LoRa node and a gateway.

Play through a year in 5-minute steps, inject faults (pipe burst, pump wear, tank contamination, faster pH electrode drift, power cut) and watch the self-calibrating sensors and alerts respond. Raw sensor readings drift; the self-calibrated readings use a two-state Kalman filter (sensor bias and drift rate; the same filter as the ESP32 firmware) updated by monthly field-kit tests (pH and TDS pens, TDS on log-gain), a Theil–Sen trend of the nightly turbidity floor, and night-time mass balance for leak detection.

- Open `index.html` in a browser, or see the live site.
- Built with three.js r128 (MIT, bundled in `js/`). All textures are drawn in code; no external assets.
- Simplified in-browser version of the project's Python digital twin (`rwedge/sim.py`). The pH filter's drift-rate process noise is set to 5e-7 so it also follows the 'pH drift' fault within a few tests. Drift and fault rates are typical values for low-cost sensors, not field measurements.

Summer Internship Phase I project, Department of ECE, RV College of Engineering, 2026. Pavan G (1RV23EC092). Guide: Dr. Tabitha Janumala. Mentor: Prathibha Kantanavar.
