> # ⚠️ WARNING: NOT OFFICIAL NORDIC SEMICONDUCTOR DATA
>
> The model, calibration and measurements here are **AI-generated or AI-based** and have **not been reviewed,
> verified or endorsed by Nordic Semiconductor**.
>
> They were produced with AI assistance (Claude) from the public Online Power Profiler and Joulescope JS220 / Logic
> captures on one nRF54L15 DK pair. Results are **rough estimates only and may be wrong**. Do not use them as specifications or for
> design decisions without verifying against official Nordic documentation and your own measurements.

# nRF54L15 Channel Sounding power estimator (unofficial)

**Access:** `index.html` is encrypted and asks for a password, so the page is not shown to visitors who come across it by chance. The password only protects the page itself:
the files in this repository (`data/measurements.csv`, the READMEs) remain readable, and a password check in the browser is not strong access control.

An interactive, single-file web page that estimates the average current of an nRF54L15 running Bluetooth Channel
Sounding (CS), plus the measurements it was calibrated against.

* **`index.html`** – the estimator. Open it in a browser (no server or network needed). Set the supply voltage, CS mode,
  steps, channels, antenna paths, TX power, timings, procedure interval and ACL settings; it shows the predicted current
  waveform, average current, power, energy per procedure and a breakdown. The measurements panel compares the
  model with every measured point and overlays the measured current trace for the selected point. A timing panel compares
  the modelled radio events (TX, RX, switching, ACL result transfer) with Logic-analyzer captures of the radio of both devices.
* **`data/measurements.csv`** – all sweep results (2896 rows: 1504 used for the calibration, including 192 rows with the ACL connection on the 1M PHY, plus a separate 1280-row validation set with distance estimation off; initiator and reflector; 1.8, 2.4, 3.0 and 3.3 V) in one table.
  See [`data/README.md`](data/README.md) for how it was measured, the column definitions and the caveats.

## What it is based on

* Phase currents and timings from the public Nordic Online Power Profiler (nRF54L15, DC/DC), TX currents per radio
  step derived from the measurements.
* Measurements on two nRF54L15 DKs with a Joulescope JS220 as series ammeter (supply set through the DK's nPM1300), 1.8–3.3 V,
  2026-11-18/19, using the SoftDevice Controller channel sounding in nRF Connect SDK v3.4.1; radio timing from a Saleae Logic Pro 8
  on the MPSL debug pins (3.0 V).
* A per-category calibration fitted to those measurements (average error about 2.4 % on the measured points with the Online Power Profiler currents, 2.3 % with the Joulescope-measured currents; 4.7 % and 7.7 % without the calibration; it
  says nothing about other boards, firmware or environments).

The measurement firmware and the scripts that produced the data are not part of this repository.

See [CHANGELOG.md](CHANGELOG.md) for what changed in each update of the page.

## License

Nordic 5-clause license (`LicenseRef-Nordic-5-Clause`), see [LICENSE](LICENSE): the software may only be used with a
Nordic Semiconductor ASA integrated circuit.
