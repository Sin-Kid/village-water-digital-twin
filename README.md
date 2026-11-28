# Village Water Digital Twin

Interactive 3D digital twin of a rural drinking-water scheme: borewell and pump, RCC overhead tank, village standposts, low-cost water-quality sensors, a solar LoRa node and a gateway.

Play through a year in 5-minute steps, inject faults (pipe burst, pump wear, tank contamination, faster pH electrode drift, power cut) and watch the self-calibrating sensors and alerts respond. Raw sensor readings drift; the self-calibrated readings use monthly field-kit tests (pH and TDS pens), a Theil–Sen trend of the nightly turbidity floor, and night-time mass balance for leak detection.

- Open `index.html` in a browser, or see the live site.
- Built with three.js r128 (MIT, bundled in `js/`). All textures are drawn in code; no external assets.
- Simplified in-browser version of the project's Python digital twin (`rwedge/sim.py`). Drift and fault rates are typical values for low-cost sensors, not field measurements.

Summer Internship Phase I project, Department of ECE, RV College of Engineering, 2026. Pavan G (1RV23EC092) and S. Vighnajit (1RV22EI043). Guide: Dr. Tabitha Janumala. Mentor: Prathibha Kantanavar.
