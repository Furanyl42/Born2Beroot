# Part 2 - Install Debian

Start the VM and choose **Install** (not Graphical install). The text installer uses less RAM, and a server has no use for graphics. Keys: arrows to move, **Enter** to select, **Space** to tick, **Tab** to reach buttons.


## 2.1 Basic questions

- Language, location, keyboard: pick yours.
- Hostname: `<login>42` (clear any pre-filled text first). Domain: blank.
- Root password and user password: strong, and already compliant with the policy.
  Part 3 makes the policy strict and you reset both at the end, so a weak choice here only creates extra work.
- Full name / username: your login.


## 2.2 Partitioning

Choose **Guided - use entire disk and set up encrypted LVM**. It builds in a
few clicks the exact structure the subject asks for: a small unencrypted
`/boot`, one LUKS-encrypted partition, and an LVM volume group carved into
several logical volumes inside it.

```text
sda (10 GB)
 |- sda1   ~800 MB  /boot    (not encrypted)
 |- sda2   extended container (1 KB placeholder)
 `- sda5   the rest (encrypted)
     `- sda5_crypt
         `- LVM group <hostname>-vg
             |- root    /
             |- home    /home
             |- var     /var
             |- tmp     /tmp
             `- swap_1  [SWAP]
```

The small `/boot` stays unencrypted because GRUB must read the kernel before it can ask for the encryption passphrase. LVM sits inside the encrypted partition so the logical volumes can be resized or added later without repartitioning — that is also how you would add a `/srv` volume for the bonus services.

1. Select the disk (the only one listed) and press **Enter**.
2. Partitioning scheme: **Separate /home, /var and /tmp partitions**.
   Spreading the system over several logical volumes mirrors the subject's example diagram and shows you understand what LVM is for.
3. **Yes** to write the changes to disk and configure encrypted volumes.
4. Enter an **encryption passphrase** twice and **write it down**.
   This passphrase unlocks the disk at every boot, and there is no recovery if you lose it.
5. The installer then overwrites the encrypted volume with random data. You can press **Cancel** to skip it: a fresh virtual disk has nothing to hide, and skipping keeps a dynamically allocated disk small.
6. Review the summary, then **Finish partitioning and write changes to disk** &gt; **Yes**.

> **Defense point:** the subject asks for "at least 2 encrypted partitions using LVM". This layout has one LUKS container (`sda5_crypt`) holding several logical volumes, exactly like the subject's own diagram. The encrypted partitions are the logical volumes: encryption sits at the LVM physical-volume level, so every LV below it is encrypted. Be ready to explain that.

> **Note:** in Guided mode the installer picks the volume sizes — that is fine, the subject's diagram is an example, not a set of requirements. Check the result with `lsblk` after the reboot, and remember LVM lets you add or resize volumes later (`lvcreate`, `lvextend`) whenever you need to.


## 2.3 Finish the installation

1. "Scan extra installation media?" &gt; **No**.
2. Mirror: your country, `deb.debian.org`, no proxy. Survey: No.
   The mirror is the package server `apt` will download from; no proxy is needed on a normal network.
3. **Software selection: untick everything** (no desktop, no SSH server). Keep only **standard system utilities**.
   The subject forbids a graphical interface, and you install SSH manually in Part 3. Standard utilities provides the basic tools the system expects (`cron` is usually included).
4. Install GRUB &gt; **Yes** &gt; `/dev/sda`.
   This writes the bootloader to the disk's boot area so the VM can start Debian.
5. Reboot, enter the encryption passphrase, log in as `<login>`.

---
[< Previous](./01-prepare-the-vm.md) | [Back to README](../README.md) | [Next >](./03-configure-the-server.md)
