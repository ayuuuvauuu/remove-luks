# Remove LUKS from Omarchy

Tested on this machine: Omarchy 4.6.3 (systemd-boot UKI), root `/dev/nvme0n1p9` (btrfs UUID `ab718b83-13a4-48f0-b11d-e17606f4e54b`), `/home` on `/dev/nvme0n1p10` (btrfs UUID `3b7c428f-6fca-4352-9a9a-f2d104788ad3`), `/boot` on `/dev/nvme0n1p7`, `/efi` on `/dev/nvme0n1p6`. Run everything from the live recovery system (Limine/CachyOS on p4).

## 1. Decrypt the root partition

### 1.1 Back up the LUKS header
- **What:** Saves a copy of the LUKS header before decrypting, so a mistake can still be undone.
- **Keep in mind:** Keep this backup until Omarchy boots fine; without the header the encrypted data is unrecoverable.
```bash
sudo mkdir -p /opt/luks-backup
sudo cryptsetup luksHeaderBackup /dev/nvme0n1p9 \
  --header-backup-file /opt/luks-backup/luks-header.img
sudo chmod 600 /opt/luks-backup/luks-header.img
```

### 1.2 Decrypt in place
- **What:** `cryptsetup reencrypt --decrypt` turns the LUKS container back into plain btrfs on `/dev/nvme0n1p9`.
- **Keep in mind:** Takes several minutes and must not be interrupted; only run with p9 unmounted. Omit `--header ...` if your header is not detached (this machine's detached header was `/opt/luks-header-temp.img`).
```bash
sudo umount /dev/nvme0n1p9 2>/dev/null
sudo cryptsetup reencrypt --decrypt --header /opt/luks-header-temp.img /dev/nvme0n1p9
```

### 1.3 Verify the partition is plain btrfs
- **What:** Confirms p9 now shows `TYPE="btrfs"` with UUID `ab718b83-13a4-48f0-b11d-e17606f4e54b` and is no longer detected as LUKS.
- **Keep in mind:** If `cryptsetup isLuks` still succeeds, stop and re-check the header path/passphrase before editing any config.
```bash
lsblk -f /dev/nvme0n1p9
sudo blkid /dev/nvme0n1p9
sudo cryptsetup isLuks /dev/nvme0n1p9 && echo "Still LUKS - stop" || echo "Not LUKS - good"
```

## 2. Mount Omarchy and edit the boot config

### 2.1 Mount the Omarchy system
- **What:** Mounts p9 at `/mnt/omarchy` plus the boot pieces at the exact paths Omarchy expects: `@omarchy-boot` at `/var/lib/omarchy/boot`, p7 at `/boot`, p6 at `/efi`.
- **Keep in mind:** p6 is the shared Windows ESP — only mount it, never format it. `@omarchy-boot` must be mounted here or `omarchy-boot-sync` refuses to rebuild.
```bash
sudo mkdir -p /mnt/omarchy
sudo mount /dev/nvme0n1p9 /mnt/omarchy
sudo mount -o subvol=@omarchy-boot /dev/nvme0n1p9 /mnt/omarchy/@/var/lib/omarchy/boot
sudo mount /dev/nvme0n1p7 /mnt/omarchy/@/boot
sudo mount /dev/nvme0n1p6 /mnt/omarchy/@/efi
```

### 2.2 Remove `encrypt` from the Omarchy mkinitcpio hook
- **What:** Edits `/mnt/omarchy/@/etc/mkinitcpio.conf.d/00-omarchy-hooks.conf` (line 45) so the busybox initramfs no longer includes the `encrypt` hook.
- **Keep in mind:** Only remove the word `encrypt` from the `HOOKS=(... block encrypt filesystems ...)` line (line 45); leave line 42 and the rest of the file untouched. The leftover double space is harmless.
```bash
sudo sed -i 's/ block encrypt filesystems / block filesystems /' /mnt/omarchy/@/etc/mkinitcpio.conf.d/00-omarchy-hooks.conf
grep -n 'HOOKS=' /mnt/omarchy/@/etc/mkinitcpio.conf.d/00-omarchy-hooks.conf
```

### 2.3 Point the kernel command line at the btrfs root
- **What:** Replaces `/mnt/omarchy/@/etc/kernel/cmdline` with the plain btrfs root line, with no LUKS parameters.
- **Keep in mind:** No `cryptdevice=`, `rd.luks.*`, or `/dev/mapper/omarchy_root` should remain; Omarchy appends its `quiet splash ...` defaults automatically during the rebuild.
```bash
echo 'root=UUID=ab718b83-13a4-48f0-b11d-e17606f4e54b rootflags=subvol=@ rw rootfstype=btrfs' \
  | sudo tee /mnt/omarchy/@/etc/kernel/cmdline
cat /mnt/omarchy/@/etc/kernel/cmdline
```

### 2.4 Delete the stale initramfs crypttab
- **What:** Removes `/mnt/omarchy/@/etc/crypttab.initramfs`, which still points at the dead LUKS UUID `1e0a9016-41a9-4814-a8e6-4f22ed8a2516`, and checks `/etc/crypttab` for leftovers.
- **Keep in mind:** The file survived the first rebuild on this machine, so delete it explicitly before rebuilding; the check should print `crypttab clean`.
```bash
sudo rm -f /mnt/omarchy/@/etc/crypttab.initramfs
sudo grep -nE 'omarchy_root|1e0a9016' /mnt/omarchy/@/etc/crypttab || echo "crypttab clean"
```

## 3. Rebuild the initramfs + UKI

### 3.1 Rebuild and publish the boot image
- **What:** Runs `omarchy-boot-rebuild` inside the Omarchy chroot: builds the initramfs without `encrypt`, builds a new UKI with the clean cmdline, publishes it, and records the new `initcpio.sha256`.
- **Keep in mind:** This is the step that actually fixes boot — editing the hook/cmdline does nothing until the UKI is rebuilt. Don't use plain `mkinitcpio -P`; Omarchy boots UKIs from `@omarchy-boot`.
```bash
sudo arch-chroot /mnt/omarchy/@ omarchy-boot-rebuild
```

### 3.2 Verify the new boot image
- **What:** Checks that the manifest has `root=UUID=ab718b83-...` with no LUKS parameters, that `entries` points at the new image, and that the recorded initcpio hash matches the edited hook.
- **Keep in mind:** On this machine the new image is `linux-omarchy-1b524a21c05d`, the new hash is `f3d85b8601ef86aef4c8d74debdc9e767cb3bf71f3c8b30bc32a2003b8fa6176`, and the old image was `5ed4e164345f`.
```bash
grep CMDLINE= /mnt/omarchy/@omarchy-boot/images/*/manifest
cat /mnt/omarchy/@omarchy-boot/entries
cat /mnt/omarchy/@/var/lib/omarchy/initcpio.sha256
```

## 4. Boot Omarchy and clean up

### 4.1 Boot the new UKI
- **What:** Unmounts everything, makes `Omarchy Boot` (`0000`) first in the firmware boot order, and reboots.
- **Keep in mind:** On this machine the order is set to `0000,0002,0001,0008,9999` (Omarchy first, Limine recovery `0002` second). For a one-time test instead use `sudo efibootmgr -n 0000`.
```bash
sudo umount -R /mnt/omarchy
sudo efibootmgr -o 0000,0002,0001,0008,9999
sudo reboot
```

### 4.2 Post-boot checks and cleanup
- **What:** Confirms Omarchy booted from plain btrfs, confirms LUKS is gone, and deletes the now-unneeded LUKS header backups from the live system.
- **Keep in mind:** Only delete the header backups after Omarchy boots fine — they are your only way back if something went wrong.
```bash
findmnt /
cat /proc/cmdline
sudo cryptsetup isLuks /dev/nvme0n1p9 || echo "LUKS removed"
sudo rm -rf /opt/luks-backup /opt/luks-p9-backup /opt/luks-header-backup.img /opt/luks-header-temp.img /opt/omarchy.img /tmp/luks-header
```

## 5. Moving `/home` to `nvme0n1p10` (new home partition)

### 5.1 Copy the old home to p10
- **What:** Mounts p10 at `/mnt/windows` and copies the old `ayu` home (`@home` subvolume on p9) onto p10.
- **Keep in mind:** Check `lsblk -f` first — p10 is the new `omarchy_home` btrfs partition (`3b7c428f-6fca-4352-9a9a-f2d104788ad3`). The trailing slash on the source copies the *contents* of `ayu/` into `/mnt/windows/ayu/`.
```bash
sudo mkdir -p /mnt/windows
sudo mount /dev/nvme0n1p10 /mnt/windows
sudo rsync -a --progress /mnt/omarchy/@home/ayu/ /mnt/windows/ayu/
```

### 5.2 Fix ownership on the new home
- **What:** Makes p10's top level `root:root 755` (like a normal `/home`) and gives `ayu` ownership of their home directory and files.
- **Keep in mind:** Use `ayu:ayu` (user *and* group) — `chown ayu` alone leaves the group as `root`. Don't recursively chown the p10 top level to `ayu`, only `/mnt/windows/ayu`.
```bash
sudo chown root:root /mnt/windows
sudo chmod 755 /mnt/windows
sudo chown -R ayu:ayu /mnt/windows/ayu
ls -ld /mnt/windows /mnt/windows/ayu
```

### 5.3 Point fstab `/home` at p10
- **What:** Replaces the `/home` line in `/mnt/omarchy/@/etc/fstab` with the p10 UUID and no subvolume option (works whether it still has `subvol=@home` or already uses p10 with a trailing comma).
- **Keep in mind:** There must be no trailing comma in the options (`noatime,compress=zstd:1`, not `zstd:1,`). Back up fstab first; keep the `btrfs` type and `0 0` dump/pass fields.
```bash
sudo cp /mnt/omarchy/@/etc/fstab /mnt/omarchy/@/etc/fstab.bak
sudo sed -i -E 's|^UUID=.*[[:space:]]/home[[:space:]]+btrfs.*|UUID=3b7c428f-6fca-4352-9a9a-f2d104788ad3  /home                  btrfs  noatime,compress=zstd:1               0 0|' /mnt/omarchy/@/etc/fstab
grep -n ' /home ' /mnt/omarchy/@/etc/fstab
```

