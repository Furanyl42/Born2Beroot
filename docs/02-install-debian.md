# Part 2 - Install Debian

Start the VM and choose **Install** (not Graphical install). The text installer uses less RAM, and a server has no use for graphics. Keys: arrows to move, **Enter** to select, **Space** to tick, **Tab** to reach buttons.


## 2.1 Basic questions

- Language, location, keyboard: pick yours.
- Hostname: `<login>42` (clear any pre-filled text first). Domain: blank.
- Root password and user password: strong, and already compliant with the policy.
  Part 3 makes the policy strict and you reset both at the end, so a weak choice here only creates extra work.
- Full name / username: your login.


## 2.2 Partitioning

Choose **Manual**. Target layout:

The small `/boot` stays unencrypted because GRUB must read the kernel before it can ask for the encryption passphrase. LVM sits inside the encrypted partition so you can resize `root`, `swap` and `home` without repartitioning.

```text
sda
 |- sda1   500 MB   /boot         (not encrypted)
 `- sda5   the rest (encrypted)
     `- LVM group <login>42-vg
         |- root   /
         |- swap   [SWAP]
         `- home   /home
```

| Logical volume | 30 GB disk | 12 GB disk |
|---|---|---|
| root | 10G | 6G |
| swap | 2G | 1G |
| home | 5G | rest |

1. Select the disk and create a **new empty partition table** (`msdos` if asked).
   This wipes any old table; `msdos` means the classic MBR layout used with BIOS.
2. FREE SPACE &gt; **Create a new partition**: `500MB`, **Primary**, **Beginning**, Ext4, mount point **/boot**.
   Primary and at the beginning keeps `/boot` simple and easy for the bootloader to find.
3. FREE SPACE &gt; new partition: `max`, **Logical**, use as **physical volume for encryption**.
   `Logical` avoids using another primary slot (four max). "Physical volume for encryption" marks it as a LUKS container instead of a filesystem.
4. **Configure encrypted volumes** &gt; Yes &gt; **Create encrypted volumes**. Tick the **big** partition only (`sda5`). Finish.
   Only the big partition is encrypted; `/boot` must remain readable to boot. Finish creates the mapper device `sda5_crypt`.
5. The disk erase can be slow. You can cancel it (Tab to &lt;Cancel&gt;); a new virtual disk has nothing to wipe.
   The erase overwrites the new volume with random data so unused space does not reveal which parts are used; a fresh disk has nothing to hide.
6. Enter an **encryption passphrase** twice and **write it down**.
   This passphrase unlocks the disk at every boot, and there is no recovery if you lose it.
7. **Configure the Logical Volume Manager** &gt; Yes &gt; **Create volume group** `<login>42-vg`, tick `sda5_crypt`.
   The volume group is the pool that the logical volumes are carved from.
8. Create 3 logical volumes: `root`, `swap`, `home` (sizes above).
   `root` holds the system, `home` your files, and `swap` is disk space used as extra memory.
9. Finish. Set `root` = Ext4 on `/`, `home` = Ext4 on `/home`, `swap` = swap area.
   Swap has no mount point because it is not a filesystem you browse.
10. **Finish partitioning and write changes to disk** &gt; Yes.

> **Note:** No Primary/Logical question? You have a GPT table, which works too. In BIOS mode create a **1 MB "Reserved BIOS boot area"** partition first, then the 500 MB `/boot`, then the encrypted one (it will be `sda3`). In EFI mode make a 500 MB "EFI System Partition" first. On GPT, the BIOS boot area is where GRUB stores its second stage, and the EFI partition holds the bootloader on UEFI systems.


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
