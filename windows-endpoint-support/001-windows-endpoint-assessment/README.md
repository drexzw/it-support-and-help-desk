# Lab 001 — Windows Endpoint Assessment and Incident Investigation

A Help Desk style investigation of a Windows 11 laptop. What began as a routine endpoint health check turned into an investigation of a hardware error that Windows Reliability Monitor had logged: `LiveKernelEvent 141`.

**Outcome:** the error was traced to a one-minute window in which the laptop's screen turned off, the system moved toward sleep, and Windows logged a HAL error (recorded in findings.md as an ACPI clock failure). The root cause is **unconfirmed**. This is an investigation, not a repair, and nothing on the machine was changed.

Technical detail and the full conclusion are in [findings.md](findings.md).

---

## The story in short

1. **Baseline.** Record what the machine is: hardware, Windows version, BIOS.
2. **Drivers.** Check the graphics driver, because Reliability Monitor flagged a hardware error.
3. **The error.** Open the Reliability Monitor entry and read its details: `LiveKernelEvent`, code `141`.
4. **The logs.** Find what Event Viewer recorded at the same moment: an error from the HAL (Hardware Abstraction Layer), Event ID 21.
5. **The power state.** Check how the laptop sleeps and what its power state was at 8:38 PM.
6. **The conclusion.** Everything happened within seconds of each other, but that is a coincidence in time, not proof of cause.

---

## How to read the evidence

Every claim below is one of two kinds:

* **Pictured:** visible in a screenshot in this lab.
* **Not pictured:** recorded in [findings.md](findings.md) but with no screenshot behind it. These are labelled as such and should be treated as notes, not proof.

---

## Environment

All values in this table are pictured.

| Component | Value |
| --- | --- |
| Manufacturer / model | Lenovo, model identifier `82QD` |
| Processor | 12th Gen Intel Core i3-1215U (1.20 GHz) |
| Memory | 8.00 GB installed (7.73 GB usable) |
| Graphics | Intel UHD Graphics (128 MB) |
| Storage | 167 GB of 238 GB used |
| Operating system | Windows 11 Home, version 26H2, build 26300.9974 |
| Windows installed on | 8/15/2025 |
| System type | 64-bit, x64-based processor |
| BIOS | `JKCN42WW`, release date 9/5/2023 |
| Graphics driver | Intel Corporation, version 32.0.101.7088, dated 7/6/2026 |

---

## Stage 1 — Endpoint baseline

The first step was to establish what the endpoint is, using Windows Settings and PowerShell.

**Settings → System → About** shows the hardware at a glance:

![System About page showing processor, RAM, graphics card and storage tiles](screenshots/01-endpoint-baseline/01-settings-about-hardware-overview.png)

The same page, scrolled to also show the Windows edition, version and build:

![System About page showing Windows 11 Home, version 26H2, build 26300.9974](screenshots/01-endpoint-baseline/02-settings-about-windows-info.png)

**PowerShell** then confirmed the manufacturer, model and BIOS:

```powershell
Get-ComputerInfo | Select-Object CsName, WindowsProductName, WindowsVersion, OsBuildNumber, CsTotalPhysicalMemory
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model
Get-CimInstance Win32_BIOS | Select-Object Manufacturer, SMBIOSBIOSVersion, ReleaseDate
```

![PowerShell output showing Lenovo model 82QD and BIOS version JKCN42WW](screenshots/01-endpoint-baseline/03-powershell-model-and-bios-info.png)

**Worth knowing:** `Get-ComputerInfo` reports `Windows 10 Home` and version `2009` here, while Settings shows Windows 11 Home 26H2. The build number (26300) is the same in both. The Settings page is the one to trust for the edition; the PowerShell product name appears to be a legacy label rather than a second operating system.

*Not pictured:* a Task Manager check of general performance and background processes.

---

## Stage 2 — Graphics driver

Reliability Monitor had reported a hardware error, so the graphics driver was recorded. Device Manager lists the adapter under **Display adapters**, and its Driver tab gives the details.

![Device Manager with the Intel UHD Graphics driver properties open](screenshots/02-graphics-driver/01-device-manager-intel-uhd-driver-details.png)

What the screenshot shows:

* Provider: Intel Corporation. Version: 32.0.101.7088. Date: 7/6/2026.
* Digital signer: Microsoft Windows Hardware Compatibility Publisher.
* **Roll Back Driver** is greyed out, so no earlier driver version is available to roll back to.
* No warning icons are visible in the part of the device tree that is shown. The list is cut off at the bottom (at *Universal Serial Bus controllers*), so this is not a check of every device.

No driver was updated or rolled back.

---

## Stage 3 — The Reliability Monitor entry

Reliability Monitor's problem details are the starting point of the whole investigation.

![Reliability Monitor problem details showing a hardware error, LiveKernelEvent code 141](screenshots/03-reliability-monitor/01-livekernelevent-141-problem-details.png)

| Field | Value |
| --- | --- |
| Problem | Hardware error |
| Date | 11/25/2026 8:38 PM |
| Status | Not reported |
| Problem event name | `LiveKernelEvent` |
| Code | `141` |
| Related files | `WATCHDOG-20261125-2038.dmp`, `sysdata.xml`, `WERInternalRequest.xml` |

Windows describes it as *"A problem with your hardware caused Windows to stop working correctly."* All four problem parameters read as repeated `a` characters, so they gave nothing further to analyse here.

*Reference knowledge, not pictured:* `LiveKernelEvent 141` is generally associated with a graphics engine timeout. That points toward a graphics-related problem. It does not, on its own, show that the GPU has failed.

*Not pictured:* the Reliability Monitor stability graph, with its historical Windows Update warnings and an improper shutdown event. The contents of the dump file were not opened or analysed.

---

## Stage 4 — Event Viewer

Next, the **System** log was searched around 8:38 PM on November 25 for anything related. One error stands out: a `HAL` error, Event ID 21, at 8:38:58 PM.

![Event Viewer showing the HAL Event ID 21 error in XML view](screenshots/04-event-viewer/01-hal-event-21-xml-details.png)

From the XML view:

* Provider: `Microsoft-Windows-HAL`, Event ID `21`, Level `2` (Error).
* Time created: `2026-11-26T03:38:58Z`. That is UTC, and it matches 8:38:58 PM local time on November 25 (UTC−7).
* Status: `3221225473`, which is `0xC0000001` in hexadecimal.

*Not pictured:* the readable message for this event, which [findings.md](findings.md) records as *"The hardware real-time clock was not set because evaluation of the ACPI Time and Alarm Device method failed."* Also not pictured: the other events recorded in the same window (Kernel-Power 506, 566, 172 and 507, Kernel-General 1 and 24, and Windows Update activity), and the provider filter for Display, Intel, `igfx`, `DxgKrnl` and Kernel-PnP, which found no matching events between 8:30 PM and 8:50 PM.

---

## Stage 5 — Modern Standby

A HAL error close to a sleep transition raised a question: how does this laptop sleep? `powercfg /a` lists the supported sleep states.

```powershell
powercfg /a
```

![powercfg /a output showing Standby S0 Low Power Idle is available and S1, S2, S3 are not](screenshots/05-modern-standby/01-powercfg-available-sleep-states.png)

* Available: **Standby (S0 Low Power Idle) Network Connected**, **Hibernate**, **Fast Startup**.
* Not available: Standby S1, S2 and S3. The output says the firmware does not support them, and that they are disabled when S0 low power idle is supported.
* Hybrid Sleep: the output says Standby (S3) is not available and that the hypervisor does not support this standby state.

This laptop uses **Modern Standby** (S0 Low Power Idle) rather than the older S3 sleep.

A **SleepStudy** report was then opened and the session around 8:38 PM was examined (session **385**).

![SleepStudy session 385 showing Screen Off, Video Idle Timeout, 9 seconds, and battery details](screenshots/05-modern-standby/02-sleepstudy-session-385-battery-and-reasons.png)

![SleepStudy session 385 System Event Log section showing lid opened, no external monitor, no AC power](screenshots/05-modern-standby/03-sleepstudy-session-385-system-event-log.png)

| Property | Value |
| --- | --- |
| Session ID | 385 |
| Start time | 2026-11-25 20:38:47 |
| Duration | 0:00:09 (9 seconds) |
| State | Screen Off |
| Entry reason | Video Idle Timeout |
| Exit reason | Transition To Sleep |
| Battery at start | 86% (36,090 of 41,950 mWh) |
| Power supply present | No, at entry and at exit |
| Lid state | Opened |
| External monitor | Not connected |
| AC power | No |

So the laptop was on battery with the lid open when the screen timed out. *Video Idle Timeout* is an ordinary power-management reason for turning a display off; it is not evidence of a driver fault.

*Not pictured:* `powercfg /lastwake`, recorded in [findings.md](findings.md) as returning a wake history count of 0. The command that generated the SleepStudy report is also not shown.

---

## Putting the timeline together

| Local time, Nov 25, 2026 | What happened | Evidence |
| --- | --- | --- |
| 8:38 PM | Reliability Monitor logs a hardware error, `LiveKernelEvent 141` | Pictured |
| 8:38:47 PM | SleepStudy session 385 starts: Screen Off, Video Idle Timeout | Pictured |
| 8:38:47 PM | Kernel-Power 506: system entering Modern Standby | Not pictured |
| 8:38:56 PM | Session 385 ends after 9 seconds with *Transition To Sleep* (start time plus duration) | Pictured, calculated |
| 8:38:58 PM | HAL Event 21 error, status `0xC0000001` (described in findings.md as an ACPI clock failure) | Pictured (error and status); description not pictured |
| 8:40:15 PM | Kernel-Power 507: system exiting Modern Standby | Not pictured |

Within about a minute, the screen went off, the laptop moved toward sleep, Windows logged a HAL error, and Reliability Monitor recorded the graphics-related event. They are close together in time.

**Close in time is not the same as cause.** The evidence cannot say whether a graphics driver problem, firmware or ACPI power-management behaviour, some other fault, or two unrelated events produced this.

---

## Conclusion

| | |
| --- | --- |
| **Confirmed** | A `LiveKernelEvent 141` hardware error occurred at 8:38 PM on 11/25/2026. A HAL Event 21 error occurred 11 seconds after a Modern Standby screen-off session began. The laptop was on battery with the lid open. |
| **Not confirmed** | The root cause. No physical GPU failure was shown. |
| **Changed** | Nothing. No driver, firmware or BIOS change was made, because the cause was not established. |

**Lab status:** investigation complete, root cause unconfirmed.

### Limits of this evidence

* The investigation was done after the fact (the screenshots were taken on December 3, 2026), using the history Windows keeps. The event was not captured live.
* The dump file was not analysed.
* Several supporting observations are in [findings.md](findings.md) without screenshots; they are marked *Not pictured* above.

### If it happens again

1. Capture the new Reliability Monitor details and dump file name.
2. Look at the Windows Error Reporting details for that event.
3. Check for Intel graphics and device events around the time.
4. Check Lenovo firmware and Intel driver compatibility.
5. Compare behaviour on battery and on AC power.
6. Test one suspected cause at a time, and verify each result.

---

## Tools and commands used

| Tool | Used for |
| --- | --- |
| Settings → System → About | Hardware, Windows edition, version and build |
| PowerShell | `Get-ComputerInfo`, `Get-CimInstance Win32_ComputerSystem`, `Get-CimInstance Win32_BIOS` |
| Device Manager | Graphics driver version, date and signer |
| Reliability Monitor | The `LiveKernelEvent 141` problem details |
| Event Viewer | The HAL Event ID 21 error in XML view |
| `powercfg /a` | Supported sleep states |
| SleepStudy report | Session 385: reasons, battery, lid, power source |

## Skills demonstrated

* Collecting an endpoint baseline with the GUI and PowerShell
* Reading Reliability Monitor problem details and Event Viewer XML
* Understanding Modern Standby and reading a SleepStudy report
* Building an incident timeline from several sources
* Separating what was proven from what was only suspected

## Files in this lab

```text
001-windows-endpoint-assessment/
├── README.md
├── findings.md
└── screenshots/
    ├── 01-endpoint-baseline/      (3 screenshots)
    ├── 02-graphics-driver/        (1 screenshot)
    ├── 03-reliability-monitor/    (1 screenshot)
    ├── 04-event-viewer/           (1 screenshot)
    └── 05-modern-standby/         (3 screenshots)
```
