# Implementation Roadmap - STM32 Vitals Monitor

Status date: May 30, 2026

This file is the **single source of truth** for the STM32 project timeline. It
separates completed work, partially complete quality gates, and future hardware
extensions so the README, requirements, and CV claims stay truthful.

Priority for the next phase comes from the 2026-05-29 profile audit
(`03-Career/Profile-Audit-and-Roadmap.md` in the vault): the public repo is the
interview centerpiece (scored 8/10), and its one expert-visible gap is
polling-only I/O. That audit reorders - it does not replace - the phases below.
Other planning docs (the vault project note) link here rather than restate.

---

## Current Status

| Phase | Item | Status | Evidence |
|---|---|---|---|
| Original build | M1-M7 - blink, UART, I2C, TMP117, MAX30102, filter, 3-layer refactor | DONE | Git history, README, hardware result screenshots |
| EXT-01 | MISRA-C / cppcheck analysis | DONE, maintain | `docs/misra.md` |
| EXT-02 | Strict warnings | DONE for syntax-only verification, CubeIDE config to keep reviewed | `verify.sh`, `.cproject` |
| EXT-03 | Requirements traceability | DONE, maintain | `docs/requirements.md`, `/* Implements */` comments |
| EXT-04 | Unity host tests | DONE | `tests/test_filter.c`, `tests/test_bpm.c` |
| EXT-05 | SysTick deterministic timing | SUPERSEDED | FreeRTOS owns SysTick at 1 kHz |
| EXT-06 | FreeRTOS task scheduler | DONE | `tasks_vitals.c`, `FreeRTOSConfig.h` |
| EXT-07 | IWDG watchdog | DONE, limited | `iwdg.c`, `docs/limitations.md` |
| EXT-08 | STOP2 low-power mode | NOT STARTED | Future hardware phase |
| EXT-09 | BPM from PPG | DONE | `bpm.c`, unit tests, UART hardware evidence |
| EXT-10 | BLE via ESP32 | NOT STARTED | Future hardware phase |
| Audit-1 | Post-launch bug audit (13 firmware bugs fixed) | DONE | Git history, `index.html` Bug Archaeology, TC-14 |
| Audit-2 | SEGGER SystemView + RTT integration | PARTIAL | Firmware/sources committed, build verified; live recording deferred (J-Link conversion, decision D-019) |
| Audit-3 | I2C IRQ + DMA migration (remove driver-layer RTOS calls) | NOT STARTED | **Next phase - see Phase A below** |

---

## Cleanup Rules

- Requirements describe current firmware only. Future work stays in this roadmap
  or in the Out of Scope table.
- Hardware PASS claims stay only when they match the current code.
- If code changes a behavior, update `docs/requirements.md`, `docs/testing.md`,
  and source traceability in the same commit.
- Do not claim clinical validity. BPM is a signal-processing demonstration, not
  a medical measurement.
- Do not claim full MISRA-C or IEC 62304 compliance. The honest claim is:
  MISRA-C awareness with documented cppcheck analysis, and IEC 62304-style
  requirements traceability.

---

## Development History (append-only - the project evolution story)

This is the from-the-start record. Completed phases are frozen; never rewrite
them. New work is appended below, never substituted in.

| # | Phase | How shipped | Result |
|---|---|---|---|
| 1 | Code quality + MISRA-C / cppcheck analysis | PR #1 | 136 findings analyzed, traceability baseline |
| 2 | SysTick calibrated delay + IWDG watchdog | PR #2 | Deterministic timing, fault recovery |
| 3 | BPM from PPG (IR peak detection) | PR #3 | Heart rate from MAX30102 |
| 4 | FreeRTOS task decomposition + queue IPC | PR #4 | sensor/uart tasks, hardware-verified |
| 5 | Post-launch bug audit | direct commits | 13 firmware bugs fixed, 15 Unity tests, TC-14 re-verified |
| 6 | SEGGER SystemView + RTT integration | direct commits | Build verified; live recording deferred (D-019) |

(The EXT-/Audit- rows in the Current Status table above are the detailed
evidence ledger for these phases.)

---

## Roadmap - Future Phases

Append-only. Original phases below are recorded as planned and are not
reordered. The 2026-05-29 profile audit did not change the plan - it added one
phase and flagged it as the priority to execute next. CAN/CAN-FD and Zephyr are
fenced off until the flagship is hardened; they are new repos, not extensions of
this one, and starting them first is the drift the audit warns against.

### -- Original plan, recorded 2026-05-16 --

### Phase A - Re-verify Current Firmware

Use the hardware currently available:

1. Clean build in STM32CubeIDE.
2. Flash `firmware/Core/Debug/Core.bin` to the Nucleo-L476RG.
3. Confirm UART at 9600 baud.
4. Confirm `TMP117 OK` and `MAX30102 OK`.
5. Record 60 seconds of output with: no finger / stable finger contact / finger
   removed.
6. Confirm BPM starts as `---`, becomes plausible with contact, and returns to
   `---` after signal loss or stale detection.
7. Save one screenshot in `results/` and update `docs/testing.md` only with what
   was actually observed.

### Phase B - STOP2 Low-Power Mode

Status: NOT STARTED.

Deliverables:

- RTC wakeup or equivalent low-power wake source.
- STOP2 entry between measurement windows.
- Clock/peripheral restoration after wake.
- Measured active and sleep current.
- Battery-life calculation in `docs/testing.md`.

### Phase C - BLE Streaming via ESP32

Status: NOT STARTED.

Deliverables:

- `ble_comms.c/h` driver for STM32 UART link to ESP32.
- ESP32 BLE GATT characteristic that publishes vitals rows.
- Phone verification with nRF Connect.
- Architecture and requirements updates.

### -- Extension, added 2026-05-29 after profile audit --

### Phase D - I2C IRQ + DMA Migration   >> NEXT / PRIORITY <<

Status: NOT STARTED. This is the next phase to execute, ahead of A-C. The
original phases above keep their place in the record; this one is flagged as
priority rather than renumbered.

Why it jumps the queue: the public `i2c.c` is busy-wait polling with
`vTaskDelay` calls inside the driver layer. This contradicts
`docs/architecture.md` (the driver layer must not call the RTOS) and reads to an
expert as "hasn't done real-time firmware." The skill already exists - the local
PEMSY lab drivers are fully interrupt-driven - so this surfaces it on the
flagship. Deepening a project already understood beats starting a new repo.

Deliverables, in order:

1. Remove every `vTaskDelay` from `i2c.c`. Replace with a hardware timeout
   (SysTick tick count / timer), never an RTOS call.
2. Rewrite I2C read/write as interrupt-driven: I2C event + error IRQ handlers, a
   transfer state machine, the calling task blocking on a task notification /
   semaphore given from the ISR.
3. Add DMA for the multi-byte sensor reads (I2C RX via DMA, half- and
   complete-transfer callbacks). This is the "sensor data acquisition pipeline"
   the embedded research flags as a top differentiator.
4. Add I2C bus recovery: 9-clock SCL pulse routine on a stuck SDA line.
5. Capture one measurement artifact with the already-integrated SystemView:
   task latency or CPU-idle before vs after. Record the number ("polling burned
   X% CPU; IRQ+DMA dropped it to Y%") - a measured number beats a claim.

Guardrails (these are what keep the migration from breaking a verified-good
repo):

- Do all of it on a branch, merged via PR - same discipline as Phases 1-4.
- Keep the working polling path until the IRQ path passes the same TC-14
  hardware run (TMP117 ~25.6-26.2 C, BPM plausible with contact, zero IWDG
  resets). The Phase A re-verify steps run as the validation for this phase.
- Update `docs/requirements.md`, `docs/testing.md`, and source traceability in
  the same commit as the behavior change (existing cleanup rule).
- While here: clean the duplicate 2026-04-07 commits with an interactive rebase
  so history reads clean.

### Fenced until the flagship is hardened

- CAN / CAN-FD gateway (STM32 FDCAN) - new repo, opens the automotive door.
- Zephyr BLE node (nRF52840) - new repo, emerging-standard differentiator.

Do not start these before Phase D ships. Starting them first is the drift the
audit warns against.

---

## Profile Claims Allowed Now

- Bare-metal STM32 C using CMSIS register access.
- I2C sensor integration with TMP117 and MAX30102.
- FreeRTOS tasks and queue-based IPC.
- IWDG watchdog for startup/task-hang recovery.
- Host-side Unity tests for hardware-independent modules.
- Requirements traceability and cppcheck/MISRA-C awareness.
- PPG-based BPM signal processing demonstration.

Hardware numbers to quote (post bug-audit, TC-14 - these are the consistent
story; use these, not the older pre-fix figures):

- TMP117: 25.6-26.2 C (corrected 7.8125 m C/LSB formula).
- MAX30102: ~1740 IR ambient rising to 164k-197k on finger contact (12.6 mA LED).
- BPM: 64-97 at rest, accurate after the DC-estimator and hysteresis fixes.
- Zero IWDG resets over the run; 15/15 host unit tests pass; cppcheck clean.

Do NOT quote the older "111 BPM, 8-minute, zero resets" figure as accurate: that
reading (TC-13) predates the audit and the DC-estimator bug was still active, so
the BPM value was unreliable. The honest framing is "hardware-verified post-fix
at 64-97 BPM (TC-14)."

Do not claim STOP2, BLE, clinical heart-rate accuracy, SpO2, or full standards
compliance until those items are implemented and verified.
