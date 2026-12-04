# Lab 001 — Technical Findings

## 1. Incident Summary

During a Windows endpoint assessment, Windows Reliability Monitor reported a hardware-related stability event.

The reported problem was:

| Property | Finding |
|---|---|
| Problem event | LiveKernelEvent |
| Error code | 141 |
| Dump file | `WATCHDOG-20261125-2038.dmp` |
| Incident date | November 25, 2026 |
| Affected subsystem under investigation | Intel UHD integrated graphics |

LiveKernelEvent 141 is associated with a graphics engine timeout. It is an indication of a graphics-related problem, but it does not independently establish physical GPU failure.

The investigation focused on identifying relevant system events around the incident.

## 2. Endpoint Baseline

| Component | Finding |
|---|---|
| Manufacturer | Lenovo |
| Model identifier | 82QD |
| Processor | Intel Core i3-1215U |
| RAM | 8 GB |
| Graphics | Intel UHD integrated graphics |
| Storage | 238 GB total |
| Operating system | Windows 11 Home |
| Version | 26H2 |
| Build | 26300.9974 |
| Graphics driver | Intel Corporation, 32.0.101.7088 |
| BIOS version | JKCN42WW |
| BIOS release date | September 5, 2023 |

### Baseline observations

- Device Manager showed no warning icons during the assessment.
- General system performance appeared normal during the inspection.
- WhatsApp had numerous background processes despite infrequent use.
- Reliability Monitor showed historical Windows Update warnings, an improper shutdown event and a hardware-related error.
- Approximately 79 GB of storage was free at the time of assessment.

These observations describe the endpoint at the time of inspection. They do not independently explain the graphics timeout.

## 3. Reliability Monitor Findings

Reliability Monitor reported:

**Problem Event Name:** `LiveKernelEvent`

**Code:** `141`

**Dump file:** `WATCHDOG-20261125-2038.dmp`

The event was treated as a graphics-related timeout requiring further investigation.

The Intel UHD integrated graphics driver was identified as:

- Provider: Intel Corporation
- Version: 32.0.101.7088
- Driver date: July 6, 2026

The driver information was recorded for reference. No driver update or rollback was performed.

## 4. Event Viewer Findings

The Windows System log was inspected around the incident.

### Relevant events

| Local time | Provider | Event ID | Observation |
|---|---|---:|---|
| 8:38:47 PM | Kernel-Power | 506 | System entering Modern Standby |
| 8:38:47 PM | Kernel-Power | 566 | Session transition |
| 8:38:52 PM | WindowsUpdateClient | 44 | Update download activity |
| 8:38:56 PM | Kernel-General | 24 | Time-zone information refreshed |
| 8:38:58 PM | Kernel-General | 1 | System time change recorded |
| 8:38:58 PM | Microsoft-Windows-HAL | 21 | ACPI clock operation failure |
| 8:39 PM | Kernel-Power | 172 | Standby connectivity state changed |
| 8:40:15 PM | Kernel-Power | 507 | System exiting Modern Standby |

Additional Wi-Fi driver information events were present during the period.

Windows Update events later in the window included successful Microsoft Store application updates.

No matching events were returned when filtering the System log for Display, Intel, igfx, DxgKrnl and Kernel-PnP providers between 8:30 PM and 8:50 PM.

### ACPI error details

The HAL Event ID 21 reported:

> The hardware real-time clock was not set because evaluation of the ACPI Time and Alarm Device method failed.

Status:

`0xC0000001`

This indicates that the ACPI clock operation was unsuccessful.

The event occurred close to the Modern Standby transition, but the evidence does not establish that it caused the graphics timeout.

## 5. Modern Standby Findings

The following command was used:

```powershell
powercfg /a
```

Available power states:

- Standby (S0 Low Power Idle) Network Connected
- Hibernate
- Fast Startup

S1, S2 and S3 were unavailable.

The following command was also executed:

```powershell
powercfg /lastwake
```

Result:

```text
Wake History Count - 0
```

This provided no recorded wake event to investigate.

### SleepStudy session 385

The SleepStudy report identified the following session:

| Property | Value |
|---|---|
| Session ID | 385 |
| Start time | November 25, 2026, 8:38:47 PM |
| Duration | 9 seconds |
| State | Screen Off |
| Entry reason | Video Idle Timeout |
| Exit reason | Transition To Sleep |
| Battery remaining at entry | 86% |
| Lid state | Opened |
| External monitor | Not Connected |
| AC power | No |

The session confirms that the endpoint was operating on battery and entered a Screen Off phase before transitioning toward sleep.

Video Idle Timeout is a normal power-management reason for turning off the display. It is not proof of a graphics driver failure.

## 6. Correlation of Findings

The following observations occurred within the same short period:

1. Windows entered Screen Off due to Video Idle Timeout.
2. Windows proceeded toward Modern Standby.
3. Event Viewer recorded an ACPI real-time clock operation failure.
4. Reliability Monitor recorded a LiveKernelEvent 141 around the same incident period.

This creates a temporal association between the graphics-related event and the power-state transition.

However, temporal proximity alone does not establish causation.

Possible areas requiring further investigation include:

- Intel UHD graphics driver behaviour during power-state transitions.
- Lenovo firmware and ACPI power-management behaviour.
- Other underlying graphics or system stability issues.

These remain possible explanations rather than confirmed findings.

## 7. Root Cause Assessment

**Status: Unconfirmed**

The investigation identified a graphics-related timeout and a nearby ACPI error during a Modern Standby transition.

The available evidence is insufficient to determine whether the underlying cause was:

- A graphics driver issue.
- Firmware or ACPI power-management behaviour.
- Another underlying hardware or software condition.
- Two unrelated events occurring at approximately the same time.

No physical GPU failure was established.

No corrective changes were made because the root cause was not confirmed.

## 8. Recommended Follow-up

If the incident recurs, the following actions would be appropriate:

1. Capture the new Reliability Monitor problem details and dump information.
2. Inspect Windows Error Reporting details for the specific LiveKernelEvent.
3. Check for relevant Intel graphics driver events and device errors.
4. Review Lenovo firmware and graphics driver compatibility.
5. Compare behaviour during battery operation and AC power.
6. Test one suspected cause at a time and verify the outcome.

Driver updates, rollbacks or BIOS changes should only be considered after reviewing compatibility and collecting sufficient evidence.

## 9. Final Conclusion

The endpoint assessment identified a LiveKernelEvent 141 associated with the Intel UHD integrated graphics subsystem.

Further investigation revealed that the incident occurred around a Modern Standby transition, during which Windows also recorded an ACPI real-time clock operation failure.

The investigation successfully established the endpoint baseline, identified the reported graphics-related error, examined relevant system events and reconstructed the surrounding power-state activity.

However, the available evidence does not establish a definitive root cause or confirm a physical hardware fault.

The incident is therefore documented as an investigated but unresolved graphics-related endpoint stability issue.

**Lab outcome:** Endpoint assessment and incident investigation completed. Root cause unconfirmed.
