# Part 1 - Prepare the host and create the VM


## 1.1 Download Debian

Download the **64-bit netinst ISO** from **https://www.debian.org/download**.

The **netinst** image is small and installs only the packages you select, which fits the minimal-server requirement.


## 1.2 Choose where to store the VM

- Use persistent storage, not your home folder (small quota). At many campuses that is `sgoinfre`; `goinfre` is usually wiped. Check your campus rules.
- Back up the VM folder to an external drive once it works.


## 1.3 Create the VM

1. VirtualBox &gt; **New**. Name `<login>42`, folder = your storage folder, ISO = the Debian ISO, Linux / Debian (64-bit).
   Use the required `<login>42` format; you will set the same value as the hostname inside Debian.
2. Tick **Skip Unattended Installation**.
   Otherwise VirtualBox answers the installer for you, and you lose the hostname and partitioning steps.
3. 1024 MB RAM, **1 CPU**.
   A text-only server runs perfectly on one CPU (the subject's own example shows 1 physical CPU); add a second only if the install feels slow.
4. Disk: **VDI**, **Pre-allocate Full Size (fixed)**, 10 GB (30 GB or more if you plan the bonus, on a storage with room for it).
   A fixed size is predictable: the file stays at 10 GB, which matters when your storage has a hard quota. With a dynamic disk the file grows silently as data is written — and never shrinks without a manual compact.


## 1.4 Port forwarding for SSH

NAT gives the VM internet access but hides it behind the host. Port forwarding exposes one host port and sends it to a port inside the VM, which is how you will SSH in.

1. Select the VM &gt; **Settings &gt; Network &gt; Adapter 1**. It must be **NAT**.
2. **Advanced &gt; Port Forwarding** &gt; green **+**, then fill in this row.

| Name | Protocol | Host IP | Host Port | Guest IP | Guest Port |
|---|---|---|---|---|---|
| ssh | TCP | 127.0.0.1 | 4242 | 10.0.2.15 | 4242 |

`127.0.0.1` accepts connections only from your own machine, `10.0.2.15` is VirtualBox NAT's default address for the VM, and guest port 4242 is where `sshd` will listen (Part 3).

---
[Back to README](../README.md) | [Next >](./02-install-debian.md)
