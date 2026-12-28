# Remove LUKS from Omarchy

Tested on this machine: Omarchy 4.6.3 (systemd-boot UKI), root `/dev/nvme0n1p9` (btrfs UUID `ab718b83-13a4-48f0-b11d-e17606f4e54b`), `/boot` on `/dev/nvme0n1p7`, `/efi` on `/dev/nvme0n1p6`. Run everything from the live recovery system (Limine/CachyOS on p4).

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
- **What:** Unmounts everything, sets `Omarchy Boot` (`0000`) as the one-time next boot entry, and reboots.
- **Keep in mind:** Firmware order starts with `0002 Limine` (recovery), then `0000 Omarchy Boot` — why a normal reboot lands back in recovery. Pick "Omarchy Boot" in the menu, or use these commands; after it boots, make it permanent with `sudo efibootmgr -o 0000,0002,0001,0008,9999`.
```bash
sudo umount -R /mnt/omarchy
sudo efibootmgr -n 0000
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
