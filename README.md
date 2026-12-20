# Hardened Ubuntu Server Lab

I installed Ubuntu Server in VirtualBox on my Windows PC, patched it, and configured SSH so I could administer it from Windows using a key. I then enabled the firewall and verified that a new SSH connection still worked.

## Lab setup

| Component | Configuration |
| --- | --- |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| VM hardware | 2 virtual CPUs, 4 GB RAM after troubleshooting, 20 GB virtual disk |
| Networking | VirtualBox NAT with Windows `127.0.0.1:2222` forwarded to Ubuntu `10.0.2.15:22` |
| Remote access | OpenSSH with a passphrase-protected Ed25519 key on Windows |

## Stage 1 · Install and patch

I installed Ubuntu Server with OpenSSH, rebooted into the installed system, and used `ip a` to check the VM's address. I ran `sudo apt update` to refresh package information and `sudo apt upgrade` to install pending updates. After rebooting, I refreshed the package list again and confirmed `apt list --upgradable` returned no packages.

![Ubuntu Server booted and APT reports all packages are up to date](Stage%201%20-%20Ubuntu%20boot%20and%20updates%20verified.png)

## Stage 2 · Secure remote access

| Change | Why it mattered | How I checked it |
| --- | --- | --- |
| Bound the NAT forward to `127.0.0.1` | Limited access to the forwarded port to my Windows PC | `Test-NetConnection` reported a successful TCP connection on port 2222 |
| Verified the server host key | Confirmed the first SSH connection reached my VM | Compared the ED25519 fingerprint in Windows with the one printed in the VirtualBox console |
| Added my Windows public key to Ubuntu | Enabled key-based login while keeping the private key on Windows | Opened a fresh SSH session using public-key authentication |
| Disabled direct root SSH login and SSH password login | Removed direct root access over SSH and the option to sign in with an account password | Validated the config with `sshd -t`, checked the effective settings with `sshd -T`, and reloaded SSH. A password-only attempt returned `Permission denied (publickey)` |
| Allowed OpenSSH and enabled UFW | Kept the SSH service reachable through the guest firewall on TCP port 22 | Checked the IPv4 and IPv6 rules with `ufw status verbose` and opened a fresh key-based session from Windows |

The screenshot below shows the final key-based connection from Windows after UFW was enabled. The passphrase prompt was for unlocking the local private key.

![Windows Terminal showing a successful SSH key login to ubuntu-lab](Stage%202%20-%20Windows%20SSH%20key%20login%20with%20firewall%20enabled.png)

## Troubleshooting

- **Installer appeared to stall.** I increased the VM's memory from 2 GB to 4 GB and retried. The installer reached setup on the next boot. I also had a temporary freeze on the profile screen that cleared on its own.
- **CPU stall and service timeouts after upgrading.** The console reported a soft lockup and watchdog timeouts after the shell prompt returned. I rebooted and verified that I could log in, reach the package repositories, and confirm there were no pending upgrades. [Upgrade and watchdog output](Stage%201%20-%20Upgrade%20output%20and%20service%20timeouts.png).
- **First TCP test failed.** I checked that Ubuntu was listening on port 22 and retested the Windows endpoint. The TCP test subsequently passed, and an SSH login confirmed the full connection path.

## Takeaway

I verified two outcomes after changing the server settings. A new Windows connection could log in with my key, and a connection restricted to password authentication was rejected.

