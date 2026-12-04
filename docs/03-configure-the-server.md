# Part 3 - Configure the server

> **Note:** You can't paste into the VM window. Type commands, or connect from your host with `ssh <login>@127.0.0.1 -p 4242` once SSH works and paste there.


## 3.1 sudo

```bash
su -                                  # become root; sudo is not set up yet
apt update                            # refresh package lists; installs nothing
apt install sudo vim                  # sudo for admin commands, vim to edit files
usermod -aG sudo <login>              # append your user to the sudo group
getent group sudo                     # check that <login> is now a member
reboot                                # group changes are applied at the next login
```

`usermod -aG` is append; without `-a` your user would be removed from its other groups. `getent group sudo` should list `<login>`. After the reboot, log in again and test with `sudo -v`: it asks for your password and refreshes the sudo timer without running a command.


## 3.2 Hostname

```bash
hostnamectl                     # show the current hostname and OS
```

It must show `<login>42`. To change it:

```bash
sudo hostnamectl set-hostname <login>42   # set the name now and at boot
sudo vim /etc/hosts                       # keep local name resolution in sync
```

Update the `127.0.1.1` line to the new name, then `sudo reboot`.

`127.0.1.1` maps the hostname to this machine locally, so programs do not need DNS to resolve it and `sudo` does not warn that it cannot resolve the host.


## 3.3 AppArmor

```bash
sudo aa-status
```

It lists the loaded AppArmor profiles and their mode. The subject requires AppArmor to be active at startup. If missing: `sudo apt install apparmor apparmor-utils`, then reboot.

If the output is too long, page through it with `sudo aa-status | less`. Use the arrow keys (or Page Up/Page Down) to scroll and `q` to quit.


## 3.4 SSH

```bash
sudo apt install openssh-server     # the SSH daemon you skipped in the installer
sudo vim /etc/ssh/sshd_config       # the daemon's configuration
```

Find the `Port` and `PermitRootLogin` lines, remove the leading `#`, and set them to:

```bash
Port 4242
PermitRootLogin no
```

`Port 4242` changes the listening port (the default 22 is heavily scanned). `PermitRootLogin no` blocks direct root login; you connect as your user and use `sudo`.

```bash
sudo systemctl restart ssh          # apply the new configuration
sudo ss -tunlp | grep 4242          # list listening sockets and filter port 4242
```

`ss -tunlp` shows TCP/UDP (`-tu`), numeric (`-n`), listening (`-l`) sockets with their process (`-p`). `sshd` should appear on port 4242 for IPv4 and IPv6. If it is still on 22, a systemd socket (`ssh.socket`) is starting it with the old port; disabling that and enabling the service makes `sshd` read your config: `sudo systemctl disable --now ssh.socket && sudo systemctl enable --now ssh`.

### Connect from the host

With the port-forwarding rule from Part 1 (`127.0.0.1:4242` to the VM), you connect from the host with:

```bash
ssh <login>@127.0.0.1 -p 4242
```

**First connection:** SSH shows the server's fingerprint (a hash of its public host key) and asks you to trust it. Accepting stores it in `~/.ssh/known_hosts`, the file where SSH remembers every server you have contacted. From then on, any change of the server's key triggers a loud warning — that is SSH protecting you from a man-in-the-middle attack.

**After rebuilding the VM** (same address, new host keys), you will see `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`. You changed the server yourself, so you know it is safe: delete the stale entry and reconnect.

```bash
ssh-keygen -f ~/.ssh/known_hosts -R "[127.0.0.1]:4242"
```

> In a real environment, never delete a known_hosts entry before verifying the new fingerprint on the server itself (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) — otherwise you would blindly accept whatever the middleman offers. Here you *are* the server administrator, so you know where the change came from.

Two files, two directions — a classic defense question:
- `~/.ssh/known_hosts` (client side): fingerprints of the **servers** you trust.
- `~/.ssh/authorized_keys` (server side): public keys of the **users** allowed in without a password.


## 3.5 Firewall

```bash
sudo apt install ufw
sudo ufw allow 4242        # open SSH; UFW creates both IPv4 and IPv6 rules
sudo ufw enable            # start the firewall now and at every boot
sudo ufw status verbose    # show the active rules
```

UFW is a simple front-end to the kernel firewall; it denies incoming connections by default, which is why only 4242 should be open. If enabling warns about disrupting SSH, accept: 4242 is already allowed, and you still have the VM console as a fallback. Test from your host: `ssh <login>@127.0.0.1 -p 4242`.


## 3.6 Password aging

```bash
sudo vim /etc/login.defs
```

```bash
PASS_MAX_DAYS 30
PASS_MIN_DAYS 2
PASS_WARN_AGE 7
```

`PASS_MAX_DAYS` = the password expires after 30 days, `PASS_MIN_DAYS` = it cannot be changed again for 2 days, and `PASS_WARN_AGE` = the warning starts 7 days before expiry. These are defaults for **new** accounts only, so also apply them to existing accounts:

```bash
sudo chage -M 30 -m 2 -W 7 <login>    # -M max days, -m min days, -W warn days
sudo chage -M 30 -m 2 -W 7 root
sudo chage -l <login>                 # list the resulting aging settings
```


## 3.7 Password strength

```bash
sudo apt install libpam-pwquality       # password-quality module for PAM
sudo vim /etc/pam.d/common-password     # PAM stack used whenever a password changes
```

Make the `pam_pwquality.so` line this (**one single line**):

```bash
password requisite pam_pwquality.so retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 reject_username difok=7 enforce_for_root
```

PAM is the authentication system used by `passwd`, `sudo` and login. Editing `common-password` makes the rule apply to every password change, not just during installation. In pwquality, a **negative** credit means "at least this many" (a positive value would mean "at most").

| Option | Meaning |
|---|---|
| `retry=3` | three attempts before the password change fails |
| `minlen=10` | at least 10 characters |
| `ucredit=-1 lcredit=-1 dcredit=-1` | at least one uppercase, one lowercase, one digit |
| `maxrepeat=3` | max 3 identical characters in a row |
| `reject_username` | no username in the password |
| `difok=7` | 7 characters different from the old password |
| `enforce_for_root` | applies to root too |


## 3.8 sudo rules

```bash
sudo mkdir -p /var/log/sudo               # log folder; -p avoids an error if it exists
sudo visudo -f /etc/sudoers.d/sudo_config # edit safely; visudo checks syntax on save
```

Files in `/etc/sudoers.d/` are included automatically, so you do not edit the main `/etc/sudoers`. `visudo` locks the file and refuses to save invalid syntax.

File contents (**each line on one line**):

```bash
Defaults passwd_tries=3
Defaults badpass_message="Wrong password, try again!"
Defaults logfile="/var/log/sudo/sudo.log"
Defaults log_input,log_output
Defaults iolog_dir="/var/log/sudo"
Defaults requiretty
Defaults secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

| Directive | What it does |
|---|---|
| `passwd_tries=3` | allows 3 wrong passwords before sudo fails |
| `badpass_message="..."` | message shown after a wrong password |
| `logfile="/var/log/sudo/sudo.log"` | file where each sudo command is recorded |
| `log_input,log_output` | records what was typed and what was printed |
| `iolog_dir="/var/log/sudo"` | directory for the detailed session logs |
| `requiretty` | sudo can only be used from a real terminal |
| `secure_path="..."` | PATH used inside sudo, so users cannot run their own binaries as root |

```bash
sudo chmod 0440 /etc/sudoers.d/sudo_config   # root/group read-only; sudo rejects loose files
sudo visudo -c                               # check the syntax of all sudoers files
```

If `visudo` shows `What now?`, press `e` to fix the file. Never press `Q` (quit without saving).


## 3.9 The user42 group

```bash
sudo groupadd user42              # create the group required by the subject
sudo usermod -aG user42 <login>   # append your user to it
getent group user42               # verify the membership
```


## 3.10 Change all passwords

Do this last, for your user and root. Both must meet the policy. Doing it after 3.6 and 3.7 means the new policy is already enforced when you set them.

```bash
passwd              # change your own password (asks for the old one)
sudo passwd root    # change root's password as root
```

---
[< Previous](./02-install-debian.md) | [Back to README](../README.md) | [Next >](./04-monitoring-and-cron.md)
