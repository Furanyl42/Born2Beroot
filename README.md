# Born2beRoot - Step-by-step guide (Debian)

A practical walkthrough from an empty VirtualBox VM to a signed submission. Read the parts in order; commands are explained as you go.

> - Replace `<login>` with your 42 login (login `wil` gives hostname `wil42`).
> - You need VirtualBox (or UTM on Apple Silicon), the Debian ISO, and persistent storage for the VM.
> - Targets **Debian 13 "trixie"**. Your subject PDF is always the reference.
> - `monitoring.sh` is **not included**: you write it yourself ([Part 4](docs/04-monitoring-and-cron.md)).

> **This is the guide index, not the project README.** The `README.md` you submit for Born2beRoot must follow the subject's own requirements (first italic line, Description, Instructions, Resources, and the required comparisons).

## Contents

| Part | What you do |
|---|---|
| [1. Prepare the VM](docs/01-prepare-the-vm.md) | Download Debian, create the VM, set up SSH port forwarding |
| [2. Install Debian](docs/02-install-debian.md) | Install with encrypted LVM and no desktop |
| [3. Configure the server](docs/03-configure-the-server.md) | sudo, hostname, AppArmor, SSH, UFW, passwords, user42 |
| [4. Monitoring and cron](docs/04-monitoring-and-cron.md) | Write `monitoring.sh` and run it every 10 minutes |
| [5. Final checks and signature](docs/05-final-checks-and-signature.md) | Verify everything, shut down, hash the disk |
| [6. Troubleshooting](docs/06-troubleshooting.md) | Fix common problems |
| [7. Defense Q&A](docs/07-defense-qa.md) | Prepare for the peer evaluation |

## How to use this guide

1. Follow the parts in order; later parts assume the earlier ones are done.
2. Run commands inside the VM unless a step says "on the host".
3. Replace every `<login>` placeholder before running a command.
4. If something fails, check [Troubleshooting](docs/06-troubleshooting.md) before changing things at random.

## Checklist

Use this as a progress tracker. Each item links to the part that covers it.

- [ ] [VM created, Debian ISO attached, port 4242 forwarded](docs/01-prepare-the-vm.md)
- [ ] [Debian installed with encrypted LVM and no desktop](docs/02-install-debian.md)
- [ ] [sudo installed, user in `sudo`](docs/03-configure-the-server.md#31-sudo)
- [ ] [Hostname `<login>42`](docs/03-configure-the-server.md#32-hostname)
- [ ] [AppArmor running](docs/03-configure-the-server.md#33-apparmor)
- [ ] [SSH on 4242, no root login](docs/03-configure-the-server.md#34-ssh)
- [ ] [UFW on, only 4242 open](docs/03-configure-the-server.md#35-firewall)
- [ ] [Password aging](docs/03-configure-the-server.md#36-password-aging) and [strength](docs/03-configure-the-server.md#37-password-strength) policy
- [ ] [sudo rules and logs](docs/03-configure-the-server.md#38-sudo-rules)
- [ ] [Group `user42`](docs/03-configure-the-server.md#39-the-user42-group)
- [ ] [All passwords changed](docs/03-configure-the-server.md#310-change-all-passwords)
- [ ] [`monitoring.sh` written, runs every 10 minutes](docs/04-monitoring-and-cron.md)
- [ ] [Final checks done, VM shut down, `signature.txt` pushed](docs/05-final-checks-and-signature.md)

## Key concepts

| Term | In one line |
|---|---|
| **VM / hypervisor** | A software computer; VirtualBox shares the host's hardware between guests. |
| **LVM** | PV (disk) -> VG (pool) -> LV (what you mount); easy to resize, here inside an encrypted partition. |
| **AppArmor** | Per-program profiles that limit what a program can access. |
| **apt / aptitude / dpkg** | `dpkg` installs one package; `apt` and `aptitude` also resolve dependencies. |
| **SSH** | Encrypted remote shell. |
| **UFW** | Simple front-end to the kernel firewall. |
| **sudo** | Runs a command as root and logs it. |
| **cron / wall** | Scheduler / broadcast to all terminals. |

More detail in [Defense Q&A](docs/07-defense-qa.md).

## Subject requirements at a glance

| Area | Requirement |
|---|---|
| OS | Latest stable Debian, **no graphical interface** |
| Disk | At least 2 **encrypted** partitions using **LVM** |
| Hostname | `<login>42` |
| Users | `<login>` belongs to `sudo` and `user42` |
| SSH | Port **4242**, **root login disabled** |
| Firewall | UFW active, **only port 4242** open |
| AppArmor | Active at startup |
| Password aging | Expires after 30 days; minimum 2 days between changes; warning 7 days before expiry |
| Password strength | At least 10 characters; uppercase + lowercase + digit; no more than 3 identical characters in a row; no username; 7+ characters different from the old password |
| Root password | Must meet the policy too, except the 7-character difference rule |
| sudo | 3 attempts; custom error message; input/output logs in `/var/log/sudo/`; TTY required; restricted `secure_path` |
| Monitoring | `monitoring.sh` broadcast to all terminals every 10 minutes |
| Submission | `signature.txt` containing the SHA-1 of the `.vdi` disk |

The optional bonus part is not covered.
