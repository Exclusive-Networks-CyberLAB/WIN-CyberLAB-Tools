# CyberLAB Toolbox

The everyday set-up jobs for CyberLAB and CloudShare Windows VMs in one PowerShell tool: build or join a domain, share
folders, grow the C: drive, get Remote Desktop to work, find out why a sign-in fails, get a server ready for a security demo.
You steer it with the arrow keys, and it asks before every important change.

![The main menu of the CyberLAB Toolbox](docs/images/main-menu.png)

**Version 2.7.0** (2026-12-29) | Windows Server 2022 and 2025 | Windows PowerShell 5.1, built into Windows |
**[Read the guide](docs/GUIDE.md)** | **[Sample files for demos](docs/SAMPLE-FILES.md)**

## Start it

On the VM, open **PowerShell as administrator** and paste this line. It downloads the newest version from GitHub and starts it.
Nothing is installed:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; 'CyberLAB Toolbox is starting, please wait...'; & { $ProgressPreference='SilentlyContinue'; iwr https://raw.githubusercontent.com/Exclusive-Networks-CyberLAB/WIN-CyberLAB-Tools/refs/heads/main/CyberLAB-quickstart.ps1 -UseBasicParsing } | iex
```

**Security software blocks this line or reports it?** It can look malicious, because malware also downloads a script and runs it
in one go. Then download the toolbox and run it the normal way:

1. Open [CyberLAB-quickstart.ps1](https://github.com/Exclusive-Networks-CyberLAB/WIN-CyberLAB-Tools/blob/main/CyberLAB-quickstart.ps1),
   click the download button (**Download raw file**) and put the file on the VM.
2. Open **PowerShell as administrator**, go to the folder with the file (for example `cd $env:USERPROFILE\Downloads`) and run
   the line below. It allows PowerShell scripts for this one start; without that, Windows refuses to run a downloaded script.

```powershell
powershell -ExecutionPolicy Bypass -File .\CyberLAB-quickstart.ps1
```

Using it more often on the same VM? In the toolbox, choose **Toolbox > Install the 'cyberlab' command and desktop shortcut**.
That saves a copy on the VM, also when you started with the line above. After that, typing `cyberlab` in a new PowerShell
window starts it, even without internet.

## What it can do

| Menu | What you do there |
| --- | --- |
| [Domain](docs/GUIDE.md#domain) | Build a new domain, join one, add another domain controller, check a controller's health, fill a lab domain with users and groups (AD Lab-prep) |
| [System overview](docs/GUIDE.md#system-overview) | See Windows, disks, network, connection checks and lab readiness on one page |
| [Expand C: drive](docs/GUIDE.md#expand-c-drive) | Use the space after you made the disk bigger in CloudShare, even with a recovery partition in the way |
| [Virtual USB drive](docs/GUIDE.md#virtual-usb-drive) | Plug a virtual drive in and out, like a USB stick |
| [Computer name](docs/GUIDE.md#computer-name) | Rename the VM |
| [Accounts and sign-in](docs/GUIDE.md#accounts-and-sign-in) | Change a password, see what runs out soon, find and fix failed sign-ins, let people use Remote Desktop, [force Remote Desktop on](docs/GUIDE.md#force-remote-desktop-on) when RDP does not connect |
| [Country and time zone](docs/GUIDE.md#country-and-time-zone) | Set time zone, date formats and keyboard for a country in one go |
| [Network and firewall](docs/GUIDE.md#network-and-firewall) | See what the firewall lets in, allow ping, scan the network |
| [Toolbox](docs/GUIDE.md#toolbox) | Updates, the `cyberlab` command, logs, a support bundle |
| [Shared folders](docs/GUIDE.md#shared-folders) | Give everyone an S: drive, share a folder with a group, an OU or a few people, share something once, connect to a share, fill a folder with [hundreds of realistic sample files](docs/SAMPLE-FILES.md) for a data-protection (DLP) demo, see who opens files |
| [Security and demo set-up](docs/GUIDE.md#security-and-demo-set-up) | Check security agents and vendor cloud addresses, prepare LDAPS and audit logging, tidy the desktop for a demo, run a [last check before the demo](docs/GUIDE.md#last-check-before-the-demo), see [what Windows just recorded](docs/GUIDE.md#event-watch), make [sample files](docs/SAMPLE-FILES.md) for a demo |

| System overview | Sign-in check |
| --- | --- |
| ![System overview](docs/images/overview.png) | ![Sign-in check](docs/images/sign-in-check.png) |

## Good to know

- **It asks first.** Changes to the domain, the C: drive, names, passwords and important settings wait for your "yes", and
  the toolbox never restarts Windows without asking you.
- **You can go back.** Where a change can be undone, the old setting is saved first, and **Put back** is on the same page or
  in the same menu.
- **Before you save a template.** **Toolbox > Still switched on** lists every change of the toolbox on this VM that can be
  put back and has not been, and says which of them make the server more open. See [the guide](docs/GUIDE.md#still-switched-on).
- **Big domains are fine.** Lists of people start with a search, so 500 users are no problem.
- **Something went wrong?** The toolbox says what happened in plain words. **Toolbox > Make a support bundle** collects the
  logs in one ZIP file. Passwords you type into the toolbox are never written to its logs.

## Contact

Questions, bugs or ideas: hayden.loader@nextgen.group

Cheers,  
Hayden.
