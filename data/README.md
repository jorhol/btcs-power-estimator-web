> # ⚠️ WARNING: NOT OFFICIAL NORDIC SEMICONDUCTOR DATA
>
> These measurements and everything derived from them are **AI-generated or AI-based** and have **not been
> reviewed, verified or endorsed by Nordic Semiconductor**. They are rough, single-setup captures: **do not use them as
> specifications or for design decisions** without verifying against official Nordic documentation and your own
> measurements.

# Measurement data

`measurements.csv` is the single table of all valid sweep runs: **440 rows, 12 datasets, 2 roles, 5 firmware builds**
(418 rows are usable for calibration). It was merged from the per-sweep result files of the measurement runs, which are not part of this repository
(neither are the raw PPK2 traces, see below).

## How it was measured

| | |
|---|---|
| Date | 2026-11-11 / 2026-11-12 |
| Software | nRF Connect SDK v3.4.1 (SoftDevice Controller channel sounding), measurement firmware not included |
| Hardware | two nRF54L15 DKs, one connected to a Power Profiler Kit II (PPK2); the DK on the PPK2 is the device under test (DUT), the other one is the CS peer. Board placement and RF distance were not recorded. |
| Supply | PPK2 in **source meter** mode, 3.0 V (1.7–3.6 V in 0.1 V steps for the `vdd` sweep), IDD→VIN, nRF→VOUT |
| Point procedure | the DUT is power cycled through the PPK2 for every point (no debug session attached), both boards are configured over their shell, CS is started, UART and logging are switched off a few seconds later, and the current is captured after that |
| Capture | at least 8 s (or 5 procedure periods, whichever is longer) at 100 kHz; the column `avg_ua` is the mean current, `std_ua` the standard deviation of 1 s windows |
| Baseline configuration | main mode 2, 3 mode-0 steps, 72 channels, 1 antenna path, AA-only RTT, 1M CS sync PHY, 2M procedure PHY, CS TX power 0 dBm, ACL connection interval 30 ms, one CS procedure every 10 connection events (3.33 Hz), subevent length 16 ms. Each sweep changes one factor around it. |

The PPK2 was moved between the two DKs for the initiator and reflector runs. The current includes everything the DK's nRF54L15 draws
through the PPK2 header, including the ACL connection that carries the CS results.

## Firmware builds (column `variant`)

| Build | What it is |
|---|---|
| `base` | one antenna path, T_PM 10 µs, controller default TX power **0 dBm** (this limits the CS TX power to 0 dBm) |
| `tx8` | like `base`, with the controller default TX power set to **+8 dBm**: CS TX power follows the setting up to +8 dBm, and the ACL connection events also transmit at +8 dBm |
| `ap4` | like `base`, with up to 4 antenna paths (2 antennas per device) |
| `tpm20`, `tpm40` | like `base`, with T_PM 20 µs / 40 µs |

## Columns

| Column | Meaning |
|---|---|
| `id`, `dataset`, `sweep` | row id; the per-sweep folder it came from; which factor the sweep varies (`mode`, `rtt`, `phy`, `channels`, `steps`, `mode0`, `rate`, `conn`, `txpower`, `txfine`, `ant`, `chsel`, `de`, `vdd`) |
| `variant`, `dut_role` | firmware build; role of the DUT on the PPK2 (`initiator` / `reflector`) |
| `vdd_mv` | supply voltage from the PPK2 |
| `valid`, `fail_cause` | 1 if the point was measured; otherwise 0 with the cause (CS did not start) |
| `valid_for_calibration` | 1 if CS actually ran (at least 10 steps per procedure were logged). The initiator's −46 dBm points only logged 3 steps. |
| `avg_ua`, `std_ua`, `peak_ua`, `capture_s` | mean current [µA], its standard deviation, the largest 100 kHz sample [µA], capture length [s] |
| `mode` … `quiet_s`, `de`, `peer_ant` | the firmware settings of the point (set through the measurement firmware's shell, `btcs set <name> <value>`). `mode`: 1, 2, 3, 21 (main 2 + sub-mode 1), 23 (main 2 + sub-mode 3). `cs_tx_dbm`: the **requested** maximum CS TX power. `conn_int`: ACL interval in 1.25 ms units. `proc_int`: CS procedure interval in connection events. `de`: 1 = cs_de distance estimation on (default). `peer_ant`: preferred peer antenna mask. |
| `effective_cs_tx_dbm` | CS TX power the radio really used: `min(cs_tx_dbm, 0)` on the builds capped at 0 dBm, `cs_tx_dbm` on `tx8` |
| `acl_tx_dbm` | TX power of the ACL connection events in that build (0 or +8 dBm) |
| `steps`, `subevents`, `n_proc_logged` | steps and subevents per procedure as logged by the initiator, and how many procedures were logged |
| `t_ip1_time_us` … `t_pm_time_us` | CS timings the controller selected, in µs |
| `subevent_length` … `maximum_procedure_length` | CS procedure parameters the controller reported |
| `ini_sel_tx_dbm`, `ref_sel_tx_dbm` | CS TX power the controller selected on the initiator / reflector (only logged from the TX power sweeps on) |
| `note` | per-dataset remarks |

An empty cell means that the value was not logged for the run.

## Things to know before using the data

* **Requested versus real TX power.** Rows from the `base`, `ap4`, `tpm20` and `tpm40` builds with `cs_tx_dbm` above 0
  transmitted at 0 dBm. Use `effective_cs_tx_dbm`, not `cs_tx_dbm`.
* **Step count follows the setting.** The controller chooses the number of steps from the subevent length and the number of
  channels, so e.g. the `channels` and `steps` sweeps change `steps`, and the current follows `steps`.
* **Failed points** (20 rows, `valid = 0`) were rejected by the controller or the firmware setup: sounding-sequence RTT
  types, the 2M 2BT PHY, antenna configurations that need the 4-antenna build, and channel selection #3c (cause not investigated).
* **Mixed vintage.** `refl_base` (reflector, 3.0 V) was measured with an earlier firmware build than the other datasets and
  was not re-measured.
* **Overlap.** `ini_tx8` is a subset of `ini_txfine`. The `de` points inside `ini_fix` are the cs_de on/off diagnostic.
* **Single setup.** One DK pair, one PPK2, one day. No unit-to-unit, temperature, or RF-environment variation was
  measured, and the PPK2's own measurement error is included.
* **Raw traces are not published.** The 10 kHz PPK2 traces behind each row (about 100 MB) are not in this repository.
  `index.html` embeds one ranging period of each trace for its overlay.

## Using the data

Load `measurements.csv` in any tool. Rows with `valid = 1` are usable measurements; `valid_for_calibration = 1` marks
the rows used for the model fit embedded in `index.html`. Use `effective_cs_tx_dbm`, not `cs_tx_dbm`.
