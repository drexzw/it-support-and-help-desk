# Lab 001 — Windows Endpoint Assessment and Incident Investigation

## Overview

This lab documents a practical Windows endpoint assessment and investigation of a graphics-related system error on a Lenovo laptop running Windows 11 Home.

The investigation began with a general endpoint health assessment and developed into an investigation of a `LiveKernelEvent 141` reported by Windows Reliability Monitor.

The objective was to understand how a Help Desk technician assesses an endpoint, gathers diagnostic evidence, investigates system events, and documents findings without making unsupported assumptions.

**Investigation outcome:** A graphics-related timeout was identified alongside a Modern Standby transition and an ACPI error. The underlying root cause remains unconfirmed.

## Objectives

- Establish a baseline of the endpoint's hardware and operating system.
- Inspect Device Manager for hardware or driver warnings.
- Use Reliability Monitor to identify system stability issues.
- Investigate a graphics-related LiveKernelEvent.
- Use Event Viewer to correlate relevant system events.
- Understand Windows Modern Standby and power-state transitions.
- Use PowerShell and `powercfg` for endpoint diagnostics.
- Record findings and distinguish confirmed facts from possible causes.

## Endpoint Environment

| Component | Specification |
|---|---|
| Manufacturer | Lenovo |
| Model identifier | 82QD |
| Processor | Intel Core i3-1215U, 12th Generation |
| RAM | 8 GB |
| Graphics | Intel UHD integrated graphics |
| Storage | 238 GB total, approximately 159 GB used at assessment |
| Operating system | Windows 11 Home |
| OS version | 26H2 |
| OS build | 26300.9974 |
| System architecture | 64-bit, x64 |

### Graphics driver

| Property | Value |
|---|---|
| Provider | Intel Corporation |
| Driver version | 32.0.101.7088 |
| Driver date | 07/06/2026 |

## Tools Used

- Windows Settings — system specifications and endpoint information.
- Device Manager — hardware and driver inspection.
- Task Manager — performance and background process inspection.
- Reliability Monitor — system stability and error investigation.
- Event Viewer — Windows System event investigation.
- PowerShell — retrieval and filtering of Windows event logs.
- `powercfg /a` — identification of supported power states.
- `powercfg /lastwake` — inspection of the last recorded wake event.
- `powercfg /sleepstudy` — investigation of Modern Standby activity.

## Investigation Workflow

### 1. Endpoint baseline assessment

Collected the laptop's specifications, Windows version, graphics information and BIOS details.

Inspected Device Manager for warning icons and observed no reported device warnings.

### 2. Performance and stability inspection

Inspected general system performance and background processes.

Reliability Monitor showed several historical Windows Update warnings, an improper shutdown event and a hardware-related error.

### 3. Graphics-related incident investigation

Reliability Monitor identified:

- Problem event: `LiveKernelEvent`
- Code: `141`
- Dump file: `WATCHDOG-20261125-2038.dmp`

The error was investigated as a graphics-related timeout. The Intel UHD integrated graphics driver version was recorded.

### 4. Event Viewer investigation

Inspected Windows System events around November 25, 2026, between approximately 8:36 PM and 8:42 PM.

Relevant findings included:

- Kernel-Power Event ID 506 — entry into Modern Standby.
- Kernel-Power Event ID 566 — session transition events.
- HAL Event ID 21 — ACPI Time and Alarm Device method failure.
- Kernel-General Event ID 1 — system time change event.

No matching events were returned by the additional graphics-provider filter during the 8:30 PM–8:50 PM investigation window.

### 5. Modern Standby investigation

Used `powercfg /a` to confirm that the endpoint supports:

- Standby (S0 Low Power Idle) Network Connected
- Hibernate
- Fast Startup

The older S1, S2 and S3 standby states were unavailable.

Used `powercfg /lastwake`, which returned a wake history count of zero.

Generated a SleepStudy report and inspected session 385, which recorded a Screen Off session beginning at 8:38:47 PM on November 25, 2026.

The session lasted nine seconds and ended with a transition to sleep.

## Results

The investigation established a timeline connecting the graphics-related incident with a Modern Standby transition and an ACPI clock error.

However, the available evidence did not establish a definitive root cause.

No hardware failure was confirmed, and no driver or firmware changes were made as part of this investigation.

See [findings.md](findings.md) for the detailed technical observations and investigation conclusion.

## Skills Demonstrated

- Windows endpoint assessment
- Hardware and driver inspection
- Windows diagnostic tools
- Event Viewer investigation
- PowerShell event-log filtering
- Windows power-management investigation
- Incident timeline reconstruction
- Technical documentation
- Evidence-based troubleshooting

## Future Improvements

Potential follow-up work includes:

- Monitoring whether LiveKernelEvent 141 recurs.
- Reviewing Windows Error Reporting details for the incident.
- Checking Lenovo firmware and Intel graphics driver compatibility.
- Comparing behaviour on battery and AC power if the issue recurs.
- Performing targeted troubleshooting only when additional evidence supports it.

## Important Notes

This was an investigation, not a confirmed repair.

The purpose was to practise a structured endpoint-support workflow and document what the evidence established. A possible relationship between graphics behaviour and power-state transitions is recorded as a hypothesis, not a proven cause.
