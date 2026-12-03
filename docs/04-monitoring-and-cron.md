# Part 4 - The monitoring script

> **Complete script:** The full version is in [4.5](#45-final-complete-script), after the wall message. The sections before it explain how each line works, so you can still explain it at defense.

`monitoring.sh` is a **bash** script that shows this on **all terminals** with `wall`, with **no errors**:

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

Useful reading: `man wall`, `man cron`, `man proc`. Test it by hand with `sudo`: no error lines and no empty fields.


## 4.1 The mental model

The script has one job:

```text
monitoring.sh  ->  builds text  ->  wall  ->  every logged-in terminal
       ^
       |
     cron (as root): at boot + every 10 minutes
```

- **Bash** collects the values and formats them.
- **`wall`** broadcasts the finished text to all terminals.
- **Cron** only starts the script on a schedule; it does not display anything itself.

The sections below show how each value is collected and how the message is assembled.


## 4.2 Bash concepts you need

| Concept | What it means here |
|---|---|
| `#!/bin/bash` | Shebang: tells the kernel to run the file with Bash. Put it on line 1. |
| `var=$(command)` | Command substitution: run `command` and store its output in `var`. No spaces around `=`. |
| `"$var"` | Quoting: keeps spaces and special characters together. |
| Pipe | Sends the output of the command on the left into the command on the right. |
| `awk` | Text processor: splits lines into fields `$1`, `$2`, ... and can calculate or format. |
| `grep -c` | Count matching lines. |
| `sort -u` | Sort and remove duplicates. |
| `wc -l` | Count lines. |
| `tail -n +2` | Skip the first line, usually a header. |
| `if command; then ...; fi` | Branch on the command's exit status: `0` means success. |
| `2>/dev/null` | Hide error messages. Use only for optional files; do not hide real bugs. |
| `chmod +x` | Make the script executable. |

A minimal skeleton looks like this:

```bash
#!/bin/bash

arch=$(uname -a)

wall <<EOF
#Architecture: $arch
EOF
```

`wall <<EOF ... EOF` is a **heredoc**: everything between the markers is fed to `wall` as its message. Because the `EOF` marker is unquoted, `$arch` is expanded. The `#` characters are printed literally.

If your system is not in English, add `export LC_ALL=C` near the top so command labels used by `awk` stay stable.


## 4.3 Collecting each value

Each value is collected with a short command. The complete script at the end combines all of them.

### Architecture and kernel

```bash
arch=$(uname -a)
```

`uname -a` prints the kernel name, hostname, kernel release, architecture and build information. That matches the subject example.

### Physical processors and virtual processors

```bash
phys_cpu=$(lscpu | awk '/Core\(s\) per socket:/ {cores=$4} /Socket\(s\):/ {sockets=$2} END {print cores*sockets}')
vcpu=$(grep -c '^processor' /proc/cpuinfo)
```

- `lscpu` shows sockets and cores per socket; multiplying them gives physical cores.
- `/proc/cpuinfo` has one `processor` line per logical CPU, so `grep -c` counts vCPUs.
- In a VM, these values are virtualized. Be ready to say: "The guest sees X sockets/cores and Y vCPUs."

A simpler alternative for physical processors is:

```bash
grep 'physical id' /proc/cpuinfo | sort -u | wc -l
```

That counts physical **sockets**, not cores. Pick one method and be able to explain it.

### RAM

```bash
mem=$(free -m | awk '/^Mem:/ {printf "%s/%sMB (%.2f%%)", $3, $2, $3*100/$2}')
```

`free -m` shows memory in MiB. On the `Mem:` line:

- `$2` = total
- `$3` = used
- `$7` = available

This prints `used/totalMB (percentage)`, matching the subject example. If you interpret "available RAM" literally, use `$7` instead of `$3` and compute `($2-$7)*100/$2`.

### Storage

```bash
disk=$(df -h --total -x tmpfs -x devtmpfs | awk '$1=="total" {printf "%s/%s (%s)", $3, $2, $5}')
```

- `df -h` shows filesystems in human-readable units.
- `--total` adds a summary line.
- `-x tmpfs -x devtmpfs` excludes RAM-backed filesystems so they do not inflate the total.
- `$3` = used, `$2` = size, `$5` = use percentage.

### CPU usage

```bash
cpu=$(vmstat 1 2 | tail -1 | awk '{printf "%.1f%%", 100 - $15}')
```

- `vmstat 1 2` takes two samples one second apart; the second line is the recent average.
- `$15` is the idle percentage; `100 - idle` is the usage.

Avoid using `top -bn1` with `$8` as the only method. When the CPU is 100% idle, `top` prints `ni,100.0` without a space, so `awk` sees `$8` as the text `id,` and reports `100.0%`. If you prefer `top`, split on commas as well:

```bash
cpu=$(top -bn1 | awk -F'[, ]+' '/^%Cpu/ {printf "%.1f%%", 100 - $8}')
```

### Last reboot

```bash
boot=$(uptime -s | cut -d: -f1,2)
```

`uptime -s` prints the boot time as `YYYY-MM-DD HH:MM:SS`; `cut -d: -f1,2` keeps the date and the hour/minute. This is more reliable than `who -b`, whose column layout changes between systems and can end up printing only `Dec 3`.

### LVM active

```bash
if lsblk | grep -q lvm; then
    lvm="yes"
else
    lvm="no"
fi
```

`lsblk` shows the block-device tree. Logical volumes have type `lvm`. `grep -q` checks silently and sets the exit status used by `if`.

### Active connections

```bash
connections=$(ss -tn state established | tail -n +2 | wc -l)
```

- `ss` shows sockets.
- `-t` = TCP, `-n` = numeric addresses.
- `state established` filters active TCP connections.
- `tail -n +2` removes the header line.
- `wc -l` counts the remaining lines.

### Users

```bash
users=$(who | wc -l)
```

`who` prints one line per login session, so this counts sessions. If you want **unique** users:

```bash
users=$(who | awk '{print $1}' | sort -u | wc -l)
```

Either can be correct if you can explain it. The first is the common interpretation of "user log".

### IPv4 and MAC

```bash
ipv4=$(ip -4 addr show scope global | awk '/inet / {print $2; exit}' | cut -d/ -f1)
mac=$(ip link show | awk '/link\/ether/ {print $2; exit}')
```

- `ip -4 addr` shows IPv4 addresses; `$2` looks like `10.0.2.15/24`, and `cut -d/ -f1` removes `/24`.
- `ip link` shows interfaces; the first `link/ether` line is the network card's MAC address.

### sudo command count

```bash
if [ -f /var/log/sudo/sudo.log ]; then
    sudo_cmds=$(grep -c 'COMMAND=' /var/log/sudo/sudo.log)
else
    sudo_cmds=0
fi
```

Your sudo configuration in Part 3 writes each sudo command to `/var/log/sudo/sudo.log` with a `COMMAND=` field. `grep -c` counts those lines. The `if` avoids an error if no sudo command has been run yet.


## 4.4 Building the wall message

Once the variables exist, print them in the subject's format:

```bash
wall <<EOF
#Architecture: $arch
#Physical CPU: $phys_cpu
#vCPU: $vcpu
#Memory Usage: $mem
#Disk Usage: $disk
#CPU load: $cpu
#Last boot: $boot
#LVM use: $lvm
#TCP Connections: $connections ESTABLISHED
#User log: $users
#Network: IP $ipv4 ($mac)
#Sudo: $sudo_cmds cmd
EOF
```

`wall` adds its own "Broadcast message from root@..." banner, which the subject says is optional. Do not use `echo` for the final output: `echo` goes to the script's stdout, which cron may mail or discard. `wall` is what reaches the terminals.


## 4.5 Final complete script

This is the complete `monitoring.sh`, installed as `/usr/local/bin/monitoring.sh`:

```bash
#!/bin/bash

export LC_ALL=C
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

arch=$(uname -a)
phys_cpu=$(lscpu | awk '/Core\(s\) per socket:/ {cores=$4} /Socket\(s\):/ {sockets=$2} END {print cores*sockets}')
vcpu=$(grep -c '^processor' /proc/cpuinfo)
mem=$(free -m | awk '/^Mem:/ {printf "%s/%sMB (%.2f%%)", $3, $2, $3*100/$2}')
disk=$(df -h --total -x tmpfs -x devtmpfs | awk '$1=="total" {printf "%s/%s (%s)", $3, $2, $5}')
cpu=$(vmstat 1 2 | tail -1 | awk '{printf "%.1f%%", 100 - $15}')
boot=$(uptime -s | cut -d: -f1,2)

if lsblk | grep -q lvm; then
    lvm="yes"
else
    lvm="no"
fi

connections=$(ss -tn state established | tail -n +2 | wc -l)
users=$(who | wc -l)
ipv4=$(ip -4 addr show scope global | awk '/inet / {print $2; exit}' | cut -d/ -f1)
mac=$(ip link show | awk '/link\/ether/ {print $2; exit}')

if [ -f /var/log/sudo/sudo.log ]; then
    sudo_cmds=$(grep -c 'COMMAND=' /var/log/sudo/sudo.log)
else
    sudo_cmds=0
fi

wall <<EOF
#Architecture: $arch
#Physical CPU: $phys_cpu
#vCPU: $vcpu
#Memory Usage: $mem
#Disk Usage: $disk
#CPU load: $cpu
#Last boot: $boot
#LVM use: $lvm
#TCP Connections: $connections ESTABLISHED
#User log: $users
#Network: IP $ipv4 ($mac)
#Sudo: $sudo_cmds cmd
EOF
```

`PATH` and `LC_ALL=C` keep the script consistent when cron runs it and keep command output in English. The sudo count uses the log path from Part 3; update it if you changed that path.

Install and schedule it with the commands in [4.6](#46-installing-and-running-it-at-boot-and-every-10-minutes).


## 4.6 Installing and running it at boot and every 10 minutes

Save the complete script from [4.5](#45-final-complete-script) as `~/monitoring.sh`, then install it:

```bash
sudo install -o root -g root -m 755 ~/monitoring.sh /usr/local/bin/monitoring.sh
```

This copies it to `/usr/local/bin`, makes root the owner, and makes it executable. Run it once by hand to check the output:

```bash
sudo /usr/local/bin/monitoring.sh
```

`cron` is the daemon. `crontab` is the table of jobs. Edit **root's** crontab because the script needs root to read the sudo log and broadcast to every terminal:

```bash
sudo crontab -u root -e
```

Add:

```bash
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=""

@reboot /usr/local/bin/monitoring.sh
*/10 * * * * /usr/local/bin/monitoring.sh
```

The five cron fields are:

```text
* * * * * command
│ │ │ │ └─ day of week (0-7)
│ │ │ └─── month (1-12)
│ │ └───── day of month (1-31)
│ └─────── hour (0-23)
└───────── minute (0-59)
```

`*/10` in the minute field means `:00, :10, :20, :30, :40, :50`.

Important details:

- **`@reboot`** is needed because the subject also asks for a display at server startup. `*/10` alone does not run at boot.
- At boot, cron may start before you log in. If no one is logged in, `wall` has no terminal to write to. You can use `@reboot sleep 10 && /usr/local/bin/monitoring.sh` to give the system a moment, but the evaluator will normally test while logged in.
- **`PATH`** matters. Cron's default is usually only `/usr/bin:/bin`, but commands like `ip` may live in `/usr/sbin` or `/sbin`. Setting `PATH` in the crontab (or inside the script) prevents "command not found" errors.
- **`MAILTO=""`** stops cron from trying to mail the script's output.
- Put the script in `/usr/local/bin`, which is in the standard PATH and in your sudo `secure_path`.

Verify:

```bash
sudo crontab -u root -l
sudo systemctl status cron
sudo journalctl -u cron -n 50 --no-pager
```

If `cron` is missing:

```bash
sudo apt install cron
sudo systemctl enable --now cron
```

To test quickly, temporarily change `*/10` to `*` (every minute), watch it run, then restore `*/10`.

To stop it at the defense **without editing the script**, comment out both crontab lines, or stop cron:

```bash
sudo crontab -u root -e     # comment the @reboot and */10 lines
# or
sudo systemctl stop cron
```

Remember that stopping cron stops **all** cron jobs, not only yours.


## 4.7 Common mistakes

- **Cron says "command not found"** — set `PATH` in the crontab or use absolute paths.
- **Script works by hand but not in cron** — cron's environment is minimal. Test with `sudo env -i PATH=/usr/bin:/bin HOME=/root /usr/local/bin/monitoring.sh`; if it fails on a command like `ip`, that command is missing from cron's default PATH.
- **No output** — make sure the script is executable, is in `/usr/local/bin`, and `wall` is running as root.
- **`wall` shows nothing at boot** — nobody may be logged in yet; test after logging in.
- **Script exits early** — avoid `set -e` with commands like `grep -c`, which return a non-zero status when they find zero matches.
- **Errors are hidden** — `2>/dev/null` can make a broken command look fine. Use it only for genuinely optional files.
- **Script is writable by your user** — since cron runs it as root, that is a privilege-escalation risk. Keep it root-owned and not group/world-writable.
- **Using `sudo` inside the script** — unnecessary; cron already runs it as root, and sudo could prompt or fail without a terminal.


## 4.8 What to explain at defense

- What each line of your script does and where the value comes from.
- The difference between **physical CPU** and **vCPU** in a VM.
- Why you use `wall` instead of `echo`.
- Why the script runs from **root's crontab**.
- Why cron needs a full `PATH`.
- How to stop the broadcast without modifying `monitoring.sh`.
- Why `@reboot` is there in addition to `*/10`.


## 4.9 Optional: timezone

```bash
timedatectl                              # show date, time and timezone
sudo timedatectl set-timezone Europe/Madrid   # set your zone (keeps date/last-boot correct)
```


---
[< Previous](./03-configure-the-server.md) | [Back to README](../README.md) | [Next >](./05-final-checks-and-signature.md)
