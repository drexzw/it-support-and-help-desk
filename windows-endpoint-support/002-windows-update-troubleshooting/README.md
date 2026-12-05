# Lab 002 — Windows Update Troubleshooting (Error 0x80240438)

A read-only investigation of a Windows 11 laptop whose Windows Update kept failing to check for updates. I collected evidence from the event log and the Windows Update log, ruled out proxy and network problems where I could, and retested. The issue stopped reproducing on its own, so the root cause stays **undetermined** and no repair was claimed.

## Summary

| Field | Details |
|---|---|
| Problem | Windows Update failed to check for updates |
| Error code | `0x80240438` (Event ID 25) |
| Failures visible in the log | November 22, November 24 and December 3, 2026 |
| Retest | December 5, 2026 |
| Result | Update searches succeeded on retest |
| Root cause | Undetermined |
| Changes made to the system | None. Every command was read-only |
| Device | Lenovo Windows 11 Home laptop. Hardware and build details are in [Lab 001](../001-windows-endpoint-assessment/README.md); not pictured in this lab |

**Evidence labels used below:** a section marked *Screenshot* is backed by an image in this lab. Anything marked *Not pictured* comes from my notes in [`findings.md`](findings.md) and [`commands.md`](commands.md), with no screenshot to back it.

---

## What I Did, Step by Step

### Step 1 — Confirm the error in the Windows Update event log

I queried the Windows Update Operational log for error-level events.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-WindowsUpdateClient/Operational'
    Level = 2
} -MaxEvents 10 -ErrorAction SilentlyContinue |
Select-Object TimeCreated, Id, LevelDisplayName, Message |
Format-List
```

![PowerShell output listing repeated Event ID 25 errors, "Windows Update failed to check for updates with error 0x80240438", dated November 22, November 24 and December 3, 2026](screenshots/01-event-log-errors/01-operational-log-event-25-errors.png)

*Screenshot.* Every event shown is Event ID 25 with the message "Windows Update failed to check for updates with error 0x80240438." The failures appear on three separate days, often a few seconds apart (for example 2:24:30 PM and 2:24:38 PM on December 3). The wording points to a failed *check for updates*, not a failed installation. This is a view of the ten most recent error events, so it does not show every failure.

### Step 2 — Read the detailed Windows Update log

I searched the readable `WindowsUpdate.log` for the error code, with four lines of context on each side.

```powershell
Select-String `
    -Path "$env:USERPROFILE\Desktop\WindowsUpdate.log" `
    -Pattern "80240438" `
    -Context 4,4 |
Select-Object -Last 10
```

![WindowsUpdate.log search results showing FAILED entries for Sync of Updates, SyncServerUpdatesInternal and Synchronize with code 80240438](screenshots/02-windows-update-log/01-windowsupdate-log-sync-failure.png)

*Screenshot.* What the log excerpt shows:

- `Sync of Updates`, `SyncServerUpdatesInternal` and `Synchronize` all recorded `*FAILED* [80240438]`.
- The scan line (`ScanQOS`) shows a `DeltaScan` against `https://tas02.cws.update.microsoft.com/ClientWebService/client.asmx`, with `NumberOfUpdatesEvaluated = 99` and `NumberOfNewUpdatesFromServiceSync = 0`.
- The retry information lists several attempts, with `IsSystemProxy` set to both `true` and `false`.
- The search ended with `Result code = 0x80240438` and `Updates found = 0`, and "All federated searches" finished with `Succeeded = 0`.

The excerpt shows *where* the scan failed but not *why*. It does not reveal a specific HTTP, TLS or network cause.

*Not pictured:* the `Get-WindowsUpdateLog` command used to generate the readable log.

### Step 3 — Check for a proxy

```powershell
netsh winhttp show proxy
```

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings" |
Select-Object ProxyEnable, ProxyServer, AutoConfigURL
```

![PowerShell showing WinHTTP direct access with no proxy server, and ProxyEnable 0 with empty ProxyServer and AutoConfigURL](screenshots/03-proxy-check/01-winhttp-and-user-proxy-settings.png)

*Screenshot.* WinHTTP reports "Direct access (no proxy server)." For the current user, `ProxyEnable` is `0` and `ProxyServer` and `AutoConfigURL` are empty. No manually configured proxy was found in these settings. This does not rule out a proxy or filter elsewhere on the network.

### Step 4 — Test DNS and TCP connectivity

I tested name resolution and a TCP connection on port 443 as separate checks.

```powershell
Resolve-DnsName download.windowsupdate.com
Test-NetConnection download.windowsupdate.com -Port 443
Test-NetConnection www.microsoft.com -Port 443
```

![PowerShell showing download.windowsupdate.com resolving through a CNAME chain to IPv6 and IPv4 addresses, and TcpTestSucceeded True for download.windowsupdate.com and www.microsoft.com on port 443](screenshots/04-network-connectivity/01-dns-resolution-and-tcp-443-tests.png)

*Screenshot.* `download.windowsupdate.com` resolved through a chain of CNAME records (`delivery.microsoft.com`, then `trafficmanager.net`, then `fastly.net`) to both an IPv6 and an IPv4 address. `TcpTestSucceeded : True` for `download.windowsupdate.com` and `www.microsoft.com` on port 443, over the Wi-Fi interface.

These results show basic name resolution and TCP reachability worked for the endpoints tested. They do not prove the full Windows Update exchange works.

*Not pictured:* DNS and TCP tests against `tas02.cws.update.microsoft.com`, the endpoint named in the log.

### Step 5 — Retest Windows Update

On December 5 I checked Windows Update again, then reviewed the last two hours of the Operational log.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-WindowsUpdateClient/Operational'
    StartTime = (Get-Date).AddHours(-2)
} -MaxEvents 20 -ErrorAction SilentlyContinue |
Select-Object TimeCreated, Id, LevelDisplayName, Message |
Format-List
```

![Windows Update settings showing "You're up to date", last checked today at 3:16 PM, with the 2026-11 Preview Update KB5132057 offered separately with a Download & install option](screenshots/05-retest/01-settings-up-to-date-preview-update-offered.png)

*Screenshot.* Windows Update reports "You're up to date," last checked at 3:16 PM. The 2026-11 Preview Update (KB5132057) is offered separately with a **Download & install** option. I did not install it as part of this lab.

![PowerShell showing Event ID 26 successful update searches at 2:19:49 PM and 3:16 PM, and Event ID 41 "An update was downloaded" at 2:20:06 PM](screenshots/05-retest/02-operational-log-successful-searches.png)

*Screenshot.*

| Time (Dec 5) | Event ID | Level | Message |
|---|---:|---|---|
| 2:19:49 PM | 26 | Information | Windows Update successfully found 1 updates |
| 2:19:49 PM | 26 | Information | Windows Update successfully found 4 updates |
| 2:20:06 PM | 41 | Information | An update was downloaded |
| 3:16:14 PM | 26 | Information | Windows Update successfully found 0 updates |
| 3:16:24 PM | 26 | Information | Windows Update successfully found 4 updates |

The 3:16 PM searches match the "Last checked" time in Settings. All five events returned are Information level, and none are errors. Event ID 41 does not say which update was downloaded.

---

## Checks Recorded in Notes Only (Not Pictured)

I ran these checks too, but there are no screenshots for them. The results below come from my lab notes, so treat them as unverified by image.

| Check | Result in notes | Details |
|---|---|---|
| Windows Update policy registry keys (WSUS, `NoAutoUpdate`) | No values configured | [`commands.md`](commands.md), section 5 |
| Service status for `wuauserv`, `bits`, `DoSvc` | `wuauserv` and `bits` Stopped (Manual), `DoSvc` Running (Automatic). Not treated as a fault on its own | [`commands.md`](commands.md), section 6 |
| HTTPS GET to the `tas02` service endpoint | HTTP 400 | [`commands.md`](commands.md), section 9 |
| Separate Event ID 41 lookup | "An update was downloaded." with no update name | [`commands.md`](commands.md), section 11 |

The HTTP 400 came from a plain GET request, not a real Windows Update client request, so it says little about whether the service works.

---

## Conclusion

Windows Update repeatedly failed to check for updates with `0x80240438`. The proxy settings I could see, DNS and TCP reachability to the endpoints I could screenshot, and the retest all came back clean, and the later update searches succeeded. I did not identify what caused the earlier failures, and I did not claim a fix, because an issue that stops reproducing is not the same as an issue that was repaired.

**Final status: Successful retest. Root cause undetermined.**

### Limitations

- The original failure was not reproduced under controlled conditions.
- A successful TCP connection does not prove the whole update exchange works.
- The Step 1 view covers only the ten most recent error events.
- Only part of the checks are backed by screenshots (see the *Not pictured* section).
- No repair was performed, so nothing here shows what would have fixed the problem.

### Suggested follow-up

- Monitor for recurrence.
- If it returns, capture fresh Operational log events and `WindowsUpdate.log` entries straight away.
- Compare the failure time with network and service activity before trying any repair.

### Skills Demonstrated

- Reading Windows Update errors from the event log with `Get-WinEvent`
- Generating and searching `WindowsUpdate.log`
- Checking proxy settings, then testing DNS and TCP separately
- Separating what was observed from what was inferred
- Reporting an unresolved issue honestly instead of claiming a fix

---

## Files in This Lab

| File | Purpose |
|---|---|
| [`commands.md`](commands.md) | Every command used, with purpose and what to look for |
| [`findings.md`](findings.md) | Full findings write-up |
| `screenshots/` | Evidence, in stage folders `01` to `05` matching the steps above |
