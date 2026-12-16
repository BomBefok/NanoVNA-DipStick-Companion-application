# DipStick Companion changelog

## 1.2 (first release)

The first version of the desktop app for the 4" NanoVNA-H4 with DipStick
(written for DT-1.17).

- Screens laid out like the unit's: Antenna Check, Multi-band Scan, Tune Mode,
  Charts (SWR, Smith, R + jX), Cable Check, Saved Results, Calibrate, Unit and
  Settings, with the firmware's five themes.
- Uses the unit's own band plans, ITU regions, analysis thresholds and
  calibration ranges and slots, ported from `dt_analyzer.c`, `dt_screens.c`
  and `dt_ui.c`.
- Export as Touchstone (.s1p) or CSV, screenshots of the unit's screen, and a
  console showing every command sent.
- A simulated unit for trying the app without a NanoVNA.
- Splash screen, and a user manual with Windows setup and USB drivers.
- Known: a calibration made from the app keeps the "imported" or "made on the
  unit" mark of the slot loaded before it, because the USB shell can't set it.
- Only run against the simulated unit so far, not yet on a real H4.
