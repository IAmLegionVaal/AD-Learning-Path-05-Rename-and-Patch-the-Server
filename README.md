# AD Learning Path 05 — Rename and Patch the Server

> **Level:** Beginner  
> **Series:** Activity 5 of 64  
> **Scope:** One standalone Active Directory lab activity.

## Objective
Rename the server to `DC01`, install current updates, validate component health and time, and create a clean pre-AD DS baseline.

## Prerequisites
- Static IP configured
- Outbound update access
- No AD DS role installed

## Procedure
1. Rename the server to `DC01` and restart.
2. Install all applicable security and cumulative updates using Windows Update, WSUS, or the lab's approved management method.
3. Repeat update checks until no immediate restart or cumulative update remains.
4. Validate DISM, SFC, Windows Time, Event Log, WMI, disk capacity, and the static IP.
5. Create a checkpoint named `02-Patched-Static-IP-Pre-ADDS` from the Hyper-V host.

## Implementation
```powershell
if ($env:COMPUTERNAME -ne 'DC01') {
    Rename-Computer -NewName 'DC01' -Force -Restart
}

# After restart
Set-TimeZone -Id 'South Africa Standard Time'
DISM.exe /Online /Cleanup-Image /ScanHealth
sfc.exe /verifyonly
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 20
```

## Validation
```powershell
Get-ComputerInfo | Select-Object CsName,WindowsProductName,WindowsVersion,OsBuildNumber
Get-Service EventLog,Winmgmt,W32Time
w32tm /query /status
Get-Volume -DriveLetter C | Select-Object SizeRemaining,Size
Get-NetIPConfiguration -InterfaceAlias LAN
```

## Evidence
Capture the computer name, OS build, installed hotfix list, DISM/SFC output, time status, disk capacity, static IP, checkpoint screenshot, actual errors and remediation, and final pass/fail state. Store only sanitized evidence under `evidence/`.

## Troubleshooting
- Rename failure: resolve a pending reboot or duplicate computer name.
- Update failure: check date/time, proxy, component store health, and disk space.
- SFC corruption: run DISM `/RestoreHealth`, reboot, and retest.

## Security notes
Patch before promotion. Do not disable Defender or Firewall simply to force updates. Never publish licence keys or complete serial information.

## Rollback
Use the clean pre-role checkpoint only before promotion. Do not use old domain-controller checkpoints as a later recovery method.

## References
- Microsoft Learn: Windows Server servicing
- Microsoft Learn: DISM and System File Checker

## Next activity
`AD-Learning-Path-06-Install-the-AD-DS-Role`
