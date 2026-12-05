# Lab 002 — Windows Update Troubleshooting Commands

This document contains the PowerShell commands used during the Windows Update troubleshooting investigation.

The commands are organized by investigation stage and include their purpose and relevant interpretation.

All commands in this lab were used for inspection, testing, or log generation. No commands were used to modify Windows Update configuration or reset system components.

---

## 1. Inspect Windows Update Operational Errors

### Retrieve recent error events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-WindowsUpdateClient/Operational'
    Level = 2
} -MaxEvents 10 -ErrorAction SilentlyContinue |
Select-Object TimeCreated, Id, LevelDisplayName, Message |
Format-List
```

**Purpose:**

Retrieve recent error-level events from the Windows Update Operational log.

**What to look for:**

- Event timestamps
- Event IDs
- Error codes
- Descriptions of failed update operations

**Lab observation:**

Repeated Event ID 25 failures were identified with error `0x80240438`.

---

## 2. Generate the Readable Windows Update Log

```powershell
Get-WindowsUpdateLog -LogPath "$env:USERPROFILE\Desktop\WindowsUpdate.log"
```

**Purpose:**

Generate a readable Windows Update log on the desktop.

**Output:**

`WindowsUpdate.log`

The generated file can be searched for specific errors and synchronization activity.

### Search for a specific error

```powershell
Select-String `
    -Path "$env:USERPROFILE\Desktop\WindowsUpdate.log" `
    -Pattern "80240438" `
    -Context 4,4 |
Select-Object -Last 10
```

**Purpose:**

Find occurrences of the Windows Update error and display surrounding log entries.

**What to look for:**

- `SyncUpdates`
- `Synchronize`
- `SyncServerUpdatesInternal`
- `RetryInformation`
- Service URLs
- Additional error codes

**Lab observation:**

The synchronization operation failed with `0x80240438`.

---

## 3. Inspect WinHTTP Proxy Configuration

```powershell
netsh winhttp show proxy
```

**Purpose:**

Inspect the system's WinHTTP proxy configuration.

**Expected output when no proxy is configured:**

```text
Direct access (no proxy server).
```

**Lab observation:**

Direct access was configured, with no WinHTTP proxy server.

---

## 4. Inspect Current User Proxy Settings

```powershell
Get-ItemProperty "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings" |
Select-Object ProxyEnable, ProxyServer, AutoConfigURL
```

**Purpose:**

Inspect the current user's Internet Settings proxy configuration.

**Values:**

| Registry Value | Purpose |
|---|---|
| ProxyEnable | Indicates whether the user proxy is enabled |
| ProxyServer | Configured proxy server |
| AutoConfigURL | Proxy automatic configuration URL |

**Lab observation:**

- ProxyEnable: 0
- ProxyServer: Empty
- AutoConfigURL: Empty

No current-user proxy was configured in the inspected settings.

---

## 5. Inspect Windows Update Policy Configuration

### Inspect Windows Update policies

```powershell
$path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate"

Get-ItemProperty $path -ErrorAction SilentlyContinue |
Select-Object WUServer, WUStatusServer, DoNotConnectToWindowsUpdateInternetLocations
```

**Purpose:**

Inspect selected machine-level Windows Update policies.

**Values:**

| Registry Value | Purpose |
|---|---|
| WUServer | Configured WSUS server |
| WUStatusServer | WSUS reporting server |
| DoNotConnectToWindowsUpdateInternetLocations | Policy controlling connections to public Windows Update locations |

### Inspect Automatic Updates policies

```powershell
Get-ItemProperty "$path\AU" -ErrorAction SilentlyContinue |
Select-Object UseWUServer, NoAutoUpdate
```

**Purpose:**

Inspect selected Automatic Updates policy values.

**Values:**

| Registry Value | Purpose |
|---|---|
| UseWUServer | Indicates whether the client is configured to use WSUS |
| NoAutoUpdate | Policy controlling automatic updates |

**Lab observation:**

Neither query returned configured values.

---

## 6. Inspect Windows Update Services

```powershell
Get-Service wuauserv, bits, DoSvc |
Select-Object Name, Status, StartType
```

**Purpose:**

Inspect the current status and startup type of important Windows Update-related services.

**Services:**

| Service Name | Description |
|---|---|
| wuauserv | Windows Update |
| bits | Background Intelligent Transfer Service |
| DoSvc | Delivery Optimization |

**Lab observation:**

| Service | Status | Startup Type |
|---|---|---|
| BITS | Stopped | Manual |
| DoSvc | Running | Automatic |
| wuauserv | Stopped | Manual |

**Important:**

A stopped service configured for Manual startup is not automatically a problem. Check whether the service is required and whether it starts when Windows needs it before diagnosing a service failure.

---

## 7. Inspect DNS Resolution

### Test the Windows Update download endpoint

```powershell
Resolve-DnsName download.windowsupdate.com
```

### Test the Windows Update service endpoint

```powershell
Resolve-DnsName tas02.cws.update.microsoft.com
```

### Test Microsoft's main website

```powershell
Resolve-DnsName www.microsoft.com
```

**Purpose:**

Verify that the system can resolve the tested Microsoft hostnames through DNS.

**What to look for:**

- DNS response
- CNAME records
- IPv4 addresses
- IPv6 addresses
- Resolution errors

**Lab observation:**

DNS resolution succeeded for the tested endpoints.

---

## 8. Test TCP Connectivity

### Test Windows Update download endpoint

```powershell
Test-NetConnection download.windowsupdate.com -Port 443
```

### Test Windows Update service endpoint

```powershell
Test-NetConnection tas02.cws.update.microsoft.com -Port 443
```

### Test Microsoft website

```powershell
Test-NetConnection www.microsoft.com -Port 443
```

**Purpose:**

Test whether the system can establish TCP connections to the tested endpoints over HTTPS port 443.

**Important output:**

```text
TcpTestSucceeded : True
```

A successful result indicates that the TCP connection was established.

It does not prove that the complete HTTPS application request or Windows Update synchronization operation succeeds.

**Lab observation:**

TCP connectivity succeeded for the tested endpoints.

---

## 9. Test the Windows Update HTTPS Endpoint

```powershell
try {
    $response = Invoke-WebRequest `
        -Uri "https://tas02.cws.update.microsoft.com/ClientWebService/client.asmx" `
        -Method Get `
        -UseBasicParsing `
        -TimeoutSec 20

    "HTTP Status: $([int]$response.StatusCode)"
}
catch {
    if ($_.Exception.Response) {
        "HTTP Status: $([int]$_.Exception.Response.StatusCode)"
        "HTTP connection reached the server, but the request was not accepted."
    }
    else {
        "Connection error: $($_.Exception.Message)"
    }
}
```

**Purpose:**

Send a basic HTTPS GET request to the Windows Update Client Web Service endpoint.

**Possible observations:**

- HTTP response code
- Timeout
- Connection error
- TLS-related error

**Lab observation:**

```text
HTTP Status: 400
```

**Interpretation:**

The server returned an HTTP response, but the simple GET request was not accepted.

This is not a complete Windows Update client request and should not be used by itself to diagnose Windows Update synchronization.

---

## 10. Inspect Recent Windows Update Events

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-WindowsUpdateClient/Operational'
    StartTime = (Get-Date).AddHours(-2)
} -MaxEvents 20 -ErrorAction SilentlyContinue |
Select-Object TimeCreated, Id, LevelDisplayName, Message |
Format-List
```

**Purpose:**

Inspect recent Windows Update activity after performing a new update check.

**Useful event IDs observed in this lab:**

| Event ID | Observed meaning |
|---|---|
| 25 | Error event associated with the synchronization failure |
| 26 | Windows Update successfully found updates |
| 41 | An update was downloaded |

**Lab observation:**

Event ID 26 recorded successful update searches on December 5.

Event ID 41 confirmed that an update had been downloaded, but did not identify the update.

---

## 11. Inspect the Download Event

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-WindowsUpdateClient/Operational'
    Id = 41
    StartTime = (Get-Date).Date
} | Select-Object TimeCreated, Message | Format-List
```

**Purpose:**

Retrieve Event ID 41 entries recorded on the current day.

**Lab observation:**

```text
An update was downloaded.
```

The event did not contain the update title or KB number in the returned message.

---

## 12. Troubleshooting Principles

During this lab, the following principles were applied:

1. Collect evidence before making changes.
2. Distinguish update scan failures from update installation failures.
3. Inspect proxy and policy settings before assuming a network problem.
4. Test DNS and TCP connectivity separately.
5. Understand that TCP connectivity does not guarantee application-level success.
6. Inspect service states without assuming that every stopped service is faulty.
7. Use fresh logs when retesting an issue.
8. Avoid resetting Windows Update components without evidence supporting that action.
9. Document what was observed separately from what was inferred.
10. Do not claim a repair when the issue simply stops reproducing.

## 13. Commands Not Used

The following repair operations were deliberately not performed:

- Deleting the `SoftwareDistribution` folder
- Resetting Windows Update components
- Running network resets
- Changing registry policy values
- Disabling Windows Firewall
- Changing Windows Update service startup types
- Running DISM or SFC as speculative repairs

The investigation was kept read-only because no confirmed underlying cause had been established.

---

## Final Outcome

The investigation identified a historical Windows Update synchronization failure with error `0x80240438`.

Subsequent Windows Update scans on December 5 completed successfully.

No system configuration changes were required or performed.

**Final status: Successful retest — root cause undetermined.**