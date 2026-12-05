# Lab 001 — Technical Findings

Detailed observations for the [lab README](README.md).

**Evidence labels used in this file**

* **Pictured:** visible in a screenshot in `screenshots/`.
* **Not pictured:** recorded during the investigation but with no screenshot. Treat as notes, not proof.
* **Reference knowledge:** general Windows knowledge, not something the screenshots show.

The investigation was done after the fact. The screenshots were taken on December 3, 2026, using the history Windows keeps about the November 25 incident. Nothing was captured live.

---

## 1. Incident Summary

Windows Reliability Monitor reported a hardware-related stability event. **Pictured:** `screenshots/03-reliability-monitor/01-livekernelevent-141-problem-details.png`

| Property | Finding |
|---|---|
| Problem | Hardware error |
| Problem event name | `LiveKernelEvent` |
| Error code | `141` |
| Date | 11/25/2026 8:38 PM |
| Status | Not reported |
| Related files | `WATCHDOG-20261125-2038.dmp`, `sysdata.xml`, `WERInternalRequest.xml` |

All four problem parameters read as repeated `a` characters, so they gave nothing further to analyse.

*Reference knowledge:* `LiveKernelEvent 141` is generally associated with a graphics engine timeout. That points toward a graphics-related problem, but it does not independently establish a physical GPU failure.

The dump file was listed by Windows but its contents were not opened or analysed.

The investigation focused on finding system events around the incident.

---

## 2. Endpoint Baseline

**Pictured:** `screenshots/01-endpoint-baseline/` (three screenshots)

| Component | Finding |
|---|---|
| Manufacturer | Lenovo |
| Model identifier | 82QD |
| Processor | 12th Gen Intel Core i3-1215U (1.20 GHz) |
| RAM | 8.00 GB installed (7.73 GB usable) |
| Graphics | Intel UHD Graphics (128 MB) |
| Storage | 167 GB of 238 GB used (about 71 GB free, calculated) |
| Operating system | Windows 11 Home |
| Version | 26H2 |
| Build | 26300.9974 |
| Windows installed on | 8/15/2025 |
| System type | 64-bit, x64-based processor |
| BIOS version | `JKCN42WW` |
| BIOS release date | 9/5/2023 |

### Note on the PowerShell product name

`Get-ComputerInfo` reported `Windows 10 Home` with version `2009`, while Settings shows Windows 11 Home 26H2. The build number (26300) matches in both. Settings is treated as authoritative for the edition; the PowerShell product name appears to be a legacy label, not a second operating system.

### Baseline observations

* **Pictured:** no warning icons are visible in the part of the Device Manager tree that is shown. The list is cut off at *Universal Serial Bus controllers*, so this is not a check of every device. `screenshots/02-graphics-driver/01-device-manager-intel-uhd-driver-details.png`
* **Not pictured:** general system performance appeared normal.
* **Not pictured:** WhatsApp had numerous background processes despite infrequent use.
* **Not pictured:** Reliability Monitor's stability graph showed historical Windows Update warnings, an improper shutdown event and a hardware-related error. Only the hardware error's details are pictured.

These observations describe the endpoint at the time of inspection. They do not independently explain the graphics timeout.

---

## 3. Graphics Driver

**Pictured:** `screenshots/02-graphics-driver/01-device-manager-intel-uhd-driver-details.png`

| Property | Value |
|---|---|
| Provider | Intel Corporation |
| Version | 32.0.101.7088 |
| Driver date | 7/6/2026 (July 6, 2026) |
| Digital signer | Microsoft Windows Hardware Compatibility Publisher |

**Roll Back Driver** is greyed out, so no earlier driver version is available to roll back to.

The driver information was recorded for reference. No driver update or rollback was performed.

---

## 4. Event Viewer Findings

The Windows System log was inspected around the incident.

### Pictured: HAL Event ID 21

`screenshots/04-event-viewer/01-hal-event-21-xml-details.png`

| Field | Value |
|---|---|
| Provider | `Microsoft-Windows-HAL` |
| Event ID | `21` |
| Level | `2` (Error) |
| Time created | `2026-11-26T03:38:58Z` (UTC), which is 8:38:58 PM local time on November 25 (UTC−7) |
| Status | `3221225473`, which is `0xC0000001` in hexadecimal |

The log view was filtered to Critical, Error and Warning events.

### Not pictured: the readable message and the surrounding events

The readable (Friendly View) message for Event 21 was recorded as:

> The hardware real-time clock was not set because evaluation of the ACPI Time and Alarm Device method failed.

This indicates that an ACPI clock operation was unsuccessful. The event occurred close to the Modern Standby transition, but the evidence does not establish that it caused the graphics timeout.

Other events recorded in the same period (**not pictured**):

| Local time | Provider | Event ID | Observation |
|---|---|---:|---|
| 8:38:47 PM | Kernel-Power | 506 | System entering Modern Standby |
| 8:38:47 PM | Kernel-Power | 566 | Session transition |
| 8:38:52 PM | WindowsUpdateClient | 44 | Update download activity |
| 8:38:56 PM | Kernel-General | 24 | Time-zone information refreshed |
| 8:38:58 PM | Kernel-General | 1 | System time change recorded |
| 8:39 PM | Kernel-Power | 172 | Standby connectivity state changed |
| 8:40:15 PM | Kernel-Power | 507 | System exiting Modern Standby |

Additional Wi-Fi driver information events were present during the period. Windows Update events later in the window included successful Microsoft Store application updates.

A filter of the System log for Display, Intel, `igfx`, `DxgKrnl` and Kernel-PnP providers between 8:30 PM and 8:50 PM returned no matching events (**not pictured**).

---

## 5. Modern Standby Findings

### Available sleep states

**Pictured:** `screenshots/05-modern-standby/01-powercfg-available-sleep-states.png`

```powershell
powercfg /a
```

* Available: Standby (S0 Low Power Idle) Network Connected, Hibernate, Fast Startup.
* Not available: Standby S1, S2 and S3. The output says the firmware does not support them, and that they are disabled when S0 low power idle is supported.
* Hybrid Sleep: the output says Standby (S3) is not available and that the hypervisor does not support this standby state.

The laptop uses Modern Standby (S0 Low Power Idle) rather than the older S3 sleep.

### Last wake

**Not pictured:**

```powershell
powercfg /lastwake
```

```text
Wake History Count - 0
```

This provided no recorded wake event to investigate. The command used to generate the SleepStudy report is also not pictured.

### SleepStudy session 385

**Pictured:** `screenshots/05-modern-standby/02-sleepstudy-session-385-battery-and-reasons.png` and `03-sleepstudy-session-385-system-event-log.png`

| Property | Value |
|---|---|
| Session ID | 385 |
| Start time | 2026-11-25 20:38:47 |
| Duration | 0:00:09 (9 seconds) |
| State | Screen Off |
| Entry reason | Video Idle Timeout |
| Exit reason | Transition To Sleep |
| Battery at start | 86% |
| Remaining charge at entry / exit | 36,090 mWh / 36,060 mWh (full charge capacity 41,950 mWh) |
| Power supply present | No, at entry and at exit |
| Lid state | Opened |
| External monitor | Not connected |
| AC power | No |
| Scenario Instance ID | 35 |

The session shows the endpoint was running on battery with the lid open and entered a Screen Off phase before transitioning toward sleep.

*Video Idle Timeout* is a normal power-management reason for turning off the display. It is not proof of a graphics driver failure.

---

## 6. Correlation of Findings

| Local time, Nov 25, 2026 | Observation | Evidence |
|---|---|---|
| 8:38 PM | Reliability Monitor records `LiveKernelEvent 141` | Pictured |
| 8:38:47 PM | SleepStudy session 385 begins: Screen Off, Video Idle Timeout | Pictured |
| 8:38:56 PM | Session 385 ends after 9 seconds, *Transition To Sleep* (start time plus duration) | Pictured, calculated |
| 8:38:58 PM | HAL Event 21 error, status `0xC0000001` | Pictured (the ACPI description is not) |

These observations fall within about one minute of each other. This creates a temporal association between the graphics-related event and the power-state transition.

**Temporal proximity alone does not establish causation.**

Possible areas requiring further investigation:

* Intel UHD graphics driver behaviour during power-state transitions.
* Lenovo firmware and ACPI power-management behaviour.
* Other underlying graphics or system stability issues.

These remain possible explanations, not confirmed findings.

---

## 7. Root Cause Assessment

**Status: Unconfirmed**

The investigation identified a graphics-related event and a nearby HAL error during a Modern Standby transition.

The available evidence is insufficient to determine whether the underlying cause was:

* A graphics driver issue.
* Firmware or ACPI power-management behaviour.
* Another underlying hardware or software condition.
* Two unrelated events occurring at approximately the same time.

No physical GPU failure was established. The dump file was not analysed.

No corrective changes were made because the root cause was not confirmed.

---

## 8. Recommended Follow-up

If the incident recurs:

1. Capture the new Reliability Monitor problem details and dump file name.
2. Inspect Windows Error Reporting details for the specific LiveKernelEvent.
3. Check for relevant Intel graphics driver events and device errors.
4. Review Lenovo firmware and graphics driver compatibility.
5. Compare behaviour during battery operation and AC power.
6. Test one suspected cause at a time and verify the outcome.

Driver updates, rollbacks or BIOS changes should only be considered after reviewing compatibility and collecting sufficient evidence.

---

## 9. Final Conclusion

The endpoint assessment identified a `LiveKernelEvent 141` hardware error, which is generally associated with graphics engine timeouts.

Further investigation showed that the incident occurred within about a minute of a Modern Standby screen-off session, and that Windows logged a HAL Event 21 error (described in the investigation notes as an ACPI real-time clock failure) 11 seconds after that session began.

The investigation established the endpoint baseline, identified the reported error, examined the relevant system events and reconstructed the surrounding power-state activity.

The available evidence does not establish a definitive root cause or confirm a physical hardware fault.

The incident is therefore documented as an investigated but unresolved graphics-related endpoint stability issue.

**Lab outcome:** Endpoint assessment and incident investigation completed. Root cause unconfirmed.
