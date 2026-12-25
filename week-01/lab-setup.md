# Lab setup (VirtualBox, 8 GB RAM host)
| VM | OS | IP | Status |
|----|----|----|--------|
| LNX-SRV01 | Ubuntu Server 26.04 | 10.10.10.30 | Done |
| WKSTN01 | Windows 10 | 10.10.10.20 | Done |
| DC-00 | Windows Server 2019 | - | Optional, not finished |

## Tests
- SSH is active on the Linux server.
- Ping from WKSTN01 to the server: 0% loss.

## Problems and fixes
- SSH failed its configuration check; fixed.
- Windows setup stopped with an unexpected restart error; got past it.

![Linux](screenshots/linux-network-ssh.png)
![Windows](screenshots/windows-network-ping.png)
