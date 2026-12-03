# Part 4 - The monitoring script (you write it)

> **Important:** This script is part of your grade, so it is not provided. Write it yourself and be ready to explain every line.

Create a **bash** script `monitoring.sh` that shows this on **all terminals** with `wall`, with **no errors**:

- OS architecture and kernel version
- Number of physical processors
- Number of virtual processors
- Available RAM and its usage rate (%)
- Available storage and its usage rate (%)
- CPU usage rate (%)
- Date and time of the last reboot
- Whether LVM is active
- Number of active connections
- Number of users on the server
- IPv4 address and MAC address
- Number of commands run with `sudo`

Each value comes from a normal command or a file under `/proc` (`/proc/cpuinfo`, `/proc/meminfo`, `df`, `uptime`, `who`, `ip`...). `wall` sends the final text to every logged-in terminal; because cron runs the script as root, it can write to all of them.

Useful reading: `man wall`, `man cron`, `man proc`. Test it by hand with `sudo`: no error lines and no empty fields.


## 4.1 Run it every 10 minutes

```bash
sudo crontab -u root -e    # edit root's cron table
```

Add this line:

```bash
*/10 * * * * /usr/local/bin/monitoring.sh
```

The five fields are minute, hour, day of month, month and day of week, followed by the command. `*/10` means every 10 minutes: :00, :10, :20, :30, :40 and :50. Root's crontab is used because the script needs root to read all values and to broadcast to every terminal.

```bash
sudo crontab -u root -l    # list root's cron table
sudo systemctl status cron # check the cron service is running
```

Changes take effect as soon as you save. If the service is missing: `sudo apt install cron`, then `sudo systemctl enable --now cron`.

- Cron starts jobs with a minimal environment (`PATH=/usr/bin:/bin`), so commands outside those folders need full paths, and the script can set its own `PATH`. Test the script exactly as cron runs it.
- To stop it at the defense **without editing the script**: put `#` at the start of the crontab line, or run `sudo systemctl stop cron`.


## 4.2 Optional: timezone

```bash
timedatectl                              # show date, time and timezone
sudo timedatectl set-timezone Europe/Madrid   # set your zone (keeps date/last-boot correct)
```

---
[< Previous](./03-configure-the-server.md) | [Back to README](../README.md) | [Next >](./05-final-checks-and-signature.md)
