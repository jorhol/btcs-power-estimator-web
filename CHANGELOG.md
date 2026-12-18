# Changelog

Changes to the estimator page (`index.html`), the model behind it and its calibration.

## 2026-12-18

### Page

- The page is no longer password protected.
- The warning banner is now an orange disclaimer: the tool is unofficial, the model was made with AI assistance and checked by Nordic employees against measurements and timing sweeps on real hardware, and you should confirm your configuration with official sources and your own measurements.

### CS step timing

- The T_RD inside a step, between the TX and RX halves, now draws RX current: the radio stays on there. Only the T_RD at the end of a step draws the turn-around current.
- The calibration is refitted for this. The average error on the measured points is 2.5 % with the Online Power Profiler currents and 2.3 % with the Joulescope-measured currents (5.0 % and 8.3 % without the calibration).

### Plot colours

- New "Plot theme" button with four themes: Nordic (the default, Nordic brand colours: TX parts in blue, RX parts in orange), Classic (the previous colours), Soft and High contrast.
- Right-click a bar in either chart, or a legend colour, to change that colour from a colour chart. Your colours are saved in the browser; "Reset colours" goes back to the theme.

## 2026-12-17

### CS step timing

- Every CS step is now built from the slots of the spec timing diagram (T_SY, T_Payload, T_GD, T_PM, T_FM, T_IP1, T_IP2, T_SW, T_RD), in the order the spec and the SoftDevice Controller use.
- Mode 0 now has the spec structure (CS_SYNC, T_RD, T_IP1, CS_SYNC, T_GD, T_FM, T_RD), which replaces the fitted gap and tail values.
- Mode 1 gets the T_RD that was missing after each packet, so the model step is no longer 5 µs shorter than the measured one.
- The modelled step pitch now equals the Logic captures in every mode: 278 / 188 / 130 / 238 µs for modes 0-3 at 1M, and 242 / 152 µs for modes 0 and 1 at 2M.
- The gap between two steps is named T_FCS (frequency change).
- T_SW is 0 µs with one antenna path, as measured, and 10 µs before every tone (extension tone included) with more paths.
- T_RD, T_FCS and the unused extension slot draw the TX/RX turn-around current; T_IP, T_GD and T_SW draw the full TX or RX current of the radio state they are in.
- The unused extension slot still comes after the final T_RD, because the radio is already ramped down there.
- How many steps fit in a subevent now uses the plain spec step length plus 48 µs per subevent, instead of 5 µs extra per step plus 33 µs.

### Procedure and subevents

- The procedure now stops at the first of: all channel steps done, 256 steps, 32 subevents, or a subevent that would end after Max_Procedure_Len.
- This reproduces the logged step and subevent counts of all 2784 measurements (the step count within ±3 steps for main mode 2 + sub-mode 1, where the controller spaces the sub-mode steps at random).
- The "Subevents / procedure" input is removed; the number of subevents follows from the settings and is shown under "Energy / procedure".
- New input "Max procedure length [ms]" in CS configuration; blank uses the NCS sample rule (procedure interval minus one ACL interval).
- Mode-2 and mode-3 sub-mode steps use a channel from the map, mode-1 sub-mode steps do not, as the measurements show.
- The number of channel steps is now channels in map × channel map repetition (new input "Channel map repetition", 1-255), shown read-only.
- "Channels in map" is limited to the spec range 15-72.
- A warning says why a procedure ends early, for example "ends after 35 of 72 channel steps: Max_Procedure_Len (270 ms)".
- The subevent-interval warning now compares the subevent interval with the subevent length you entered, not with the modelled subevent.

### CS configuration inputs

- "Sub-mode" offers only the combinations the spec allows (main mode 1: none; main mode 2: 1 or 3; main mode 3: 2), and "0" is shown as "None".
- Main mode 3 with sub-mode 2 is now accepted.
- "Main-mode repetition" is replaced by "Main-mode steps before a sub-mode step" (Main_Mode_Steps, 2-255).
- A note says that Main_Mode_Repetition and the random choice of main-mode steps between sub-mode steps are not modelled.
- The "Tone extension slot" option is removed, because the extension slot is always part of a phase-based step.
- The RTT payload list offers only what the SoftDevice Controller supports (AA only, random 32/64/96/128 bits), with AA only as the default.
- The default CS sync PHY is now 2M.

### Scheduling and ACL

- The ranging-rate input is replaced by "CS procedure interval [conn. intervals]", with the resulting rate shown in parentheses.
- "ACL conn. interval" must now be 7.5 ms to 4 s in steps of 1.25 ms, as in the Core Spec.
- A separate "ACL connection events" checkbox replaces the old "0 = off" interval setting.
- "Result transfer over ACL" is renamed "RAS data transfer over ACL" and sits next to "RAS data / segment [B]".
- The CS subevent now starts 8.03 ms after its ACL event (radio start to radio start), as measured in every Logic capture; it was 7.7 ms.
- The offset is shortened when needed so that the subevent (plus 0.27 ms) ends before the next ACL event, as the measurements show.
- ACL events that fall inside a CS subevent are skipped and no longer counted, which removes most of the over-estimate at 7.5 and 15 ms ACL intervals.

### Wake-up and idle time

- "Wake margin" is replaced by "HFCLK latency [µs] (MPSL)", the firmware setting `CONFIG_MPSL_HFCLK_LATENCY` (default 1650 µs).
- The standby before each CS subevent, RAS transfer and ACL event is now the HFCLK latency minus the HFXO start-up, about 1150 µs instead of 300 µs, as the traces show.
- A CS subevent now has about 0.4 ms of stack set-up (about 175 µs of CPU, then standby) before its radio starts, so the chip wakes about 2.2 ms before a CS subevent and 1.8 ms before an ACL event.
- The wake-up is placed before each event, so the on-air times do not move.
- The chip now always sleeps in a gap that is long enough for the full wake-up, as the traces show, instead of staying in standby when that looked cheaper.

### CPU time

- CPU time is split into "CPU: Bluetooth stack" (step interrupts, HCI subevent results, RAS packets; fixed) and "CPU: application" (initiator only).
- The new "Application processing (initiator)" choice sets the application's work after every procedure: None (0 µs), Parse ranging data (about 620 µs), or Parse + distance estimation (about 730 µs + 13 µs per phase-based step).
- The default is None.
- "CPU per step" is removed, because it was stack time.

### Breakdown, timeline and labels

- The breakdown rows now say where the current goes, for example "CS steps: radio TX", "RAS transfer: packets" and "ACL events: wake-up, CPU", and every row has a tooltip.
- The timeline hover text and legend use the spec slot names, for example "CS_SYNC TX (T_SY)", "Interlude period (T_IP2)" and "Frequency change (T_FCS)".
- The radio start-up from DISABLED (about 2.4 mA) has its own colour, separate from the TX/RX turn-around (about 1.9 mA).
- The unused extension slot has its own colour, separate from sleep.
- The CS subevent set-up is shown as "CPU: CS subevent set-up (before the radio starts)".
- Every input now has a tooltip.
- Measurement labels show the TX power the radio actually used when the build capped it, for example "cs_tx_dbm=4 (ran at 0)".

### Page behaviour

- The page now opens with the default settings instead of a loaded measurement; pick a measurement in the table to overlay its trace.
- Zooming in or out is limited, which fixes a hang when zooming in very far.
- Number fields check their range while you type, so a half-typed value (such as an ACL interval of 0) no longer hangs the page.

### Calibration

- The calibration is refitted to the new model on the same 1504 measured points.
- Average error with the Online Power Profiler currents: 2.4 % calibrated, 4.7 % uncalibrated.
- Average error with the Joulescope-measured radio currents: 2.3 % calibrated, 7.7 % uncalibrated.
