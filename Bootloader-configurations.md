# Systemd bootloader entries (Nvidia graphics)
```
echo "title   Antergos" > /boot/loader/entries/antergos.conf
echo "linux   /vmlinuz-linux-ck-$MARCH" >> /boot/loader/entries/antergos.conf
echo "initrd  /intel-ucode.img" >> /boot/loader/entries/antergos.conf
echo "initrd  /initramfs-linux-ck-$MARCH.img" >> /boot/loader/entries/antergos.conf
echo -n "options cryptdevice=UUID=`blkid -s UUID -o value /dev/sda2`:system:allow-discards system=UUID=`blkid -s UUID -o value /dev/mapper/system`" >> /boot/loader/entries/antergos.conf
echo ' rw quiet nvidia-drm.modeset=1 acpi_osi=Linux acpi_osi="!Windows 2012" loglevel=3 rd.systemd.show_status=auto rd.udev.log-priority=3' >> /boot/loader/entries/antergos.conf
```

```
echo "title   Antergos (fallback)" > /boot/loader/entries/antergos-fallback.conf
echo "linux   /vmlinuz-linux-ck-$MARCH" >> /boot/loader/entries/antergos-fallback.conf
echo "initrd  /intel-ucode.img" >> /boot/loader/entries/antergos-fallback.conf
echo "initrd  /initramfs-linux-ck-$MARCH-fallback.img" >> /boot/loader/entries/antergos-fallback.conf
echo -n "options cryptdevice=UUID=`blkid -s UUID -o value /dev/sda2`:system:allow-discards system=UUID=`blkid -s UUID -o value /dev/mapper/system`" >> /boot/loader/entries/antergos-fallback.conf
echo ' rw quiet nvidia-drm.modeset=1 acpi_osi=Linux acpi_osi="!Windows 2012" loglevel=3 rd.systemd.show_status=auto rd.udev.log-priority=3' >> /boot/loader/entries/antergos-fallback.conf
```

# Systemd bootloader entries (Intel graphics - pre Skylake)
```
echo "title   Antergos" > /boot/loader/entries/antergos.conf
echo "linux   /vmlinuz-linux-ck-$MARCH" >> /boot/loader/entries/antergos.conf
echo "initrd  /intel-ucode.img" >> /boot/loader/entries/antergos.conf
echo "initrd  /initramfs-linux-ck-$MARCH.img" >> /boot/loader/entries/antergos.conf
echo -n "options cryptdevice=UUID=`blkid -s UUID -o value /dev/sda2`:system:allow-discards system=UUID=`blkid -s UUID -o value /dev/mapper/system`" >> /boot/loader/entries/antergos.conf
echo ' rw quiet i915.modeset=1 i915.enable_fbc=0 i915.enable_rc6=0 i915.enable_psr=0 i915.nuclear_pageflip=1 i915.disable_power_well=0 acpi_osi=Linux acpi_osi="!Windows 2012" loglevel=3 rd.systemd.show_status=auto rd.udev.log-priority=3' >> /boot/loader/entries/antergos.conf
```

```
echo "title   Antergos (fallback)" > /boot/loader/entries/antergos-fallback.conf
echo "linux   /vmlinuz-linux-ck-$MARCH" >> /boot/loader/entries/antergos-fallback.conf
echo "initrd  /intel-ucode.img" >> /boot/loader/entries/antergos-fallback.conf
echo "initrd  /initramfs-linux-ck-$MARCH-fallback.img" >> /boot/loader/entries/antergos-fallback.conf
echo -n "options cryptdevice=UUID=`blkid -s UUID -o value /dev/sda2`:system:allow-discards system=UUID=`blkid -s UUID -o value /dev/mapper/system`" >> /boot/loader/entries/antergos-fallback.conf
echo ' rw quiet i915.modeset=1 i915.enable_fbc=0 i915.enable_rc6=0 i915.enable_psr=0 i915.nuclear_pageflip=1 i915.disable_power_well=0 acpi_osi=Linux acpi_osi="!Windows 2012" loglevel=3 rd.systemd.show_status=auto rd.udev.log-priority=3' >> /boot/loader/entries/antergos-fallback.conf
```

# Systemd bootloader entries (Intel graphics - Skylake+)
```
echo "title   Antergos" > /boot/loader/entries/antergos.conf
echo "linux   /vmlinuz-linux-ck-$MARCH" >> /boot/loader/entries/antergos.conf
echo "initrd  /intel-ucode.img" >> /boot/loader/entries/antergos.conf
echo "initrd  /initramfs-linux-ck-$MARCH.img" >> /boot/loader/entries/antergos.conf
echo -n "options cryptdevice=UUID=`blkid -s UUID -o value /dev/sda2`:system:allow-discards system=UUID=`blkid -s UUID -o value /dev/mapper/system`" >> /boot/loader/entries/antergos.conf
echo ' rw quiet i915.modeset=1 i915.enable_fbc=0 i915.enable_rc6=0 i915.enable_psr=0 i915.nuclear_pageflip=1 i915.enable_guc_loading=1 i915.enable_guc_submission=1 i915.disable_power_well=0 acpi_osi=Linux acpi_osi="!Windows 2012" loglevel=3 rd.systemd.show_status=auto rd.udev.log-priority=3' >> /boot/loader/entries/antergos.conf
```

```
echo "title   Antergos (fallback)" > /boot/loader/entries/antergos-fallback.conf
echo "linux   /vmlinuz-linux-ck-$MARCH" >> /boot/loader/entries/antergos-fallback.conf
echo "initrd  /intel-ucode.img" >> /boot/loader/entries/antergos-fallback.conf
echo "initrd  /initramfs-linux-ck-$MARCH-fallback.img" >> /boot/loader/entries/antergos-fallback.conf
echo -n "options cryptdevice=UUID=`blkid -s UUID -o value /dev/sda2`:system:allow-discards system=UUID=`blkid -s UUID -o value /dev/mapper/system`" >> /boot/loader/entries/antergos-fallback.conf
echo ' rw quiet i915.modeset=1 i915.enable_fbc=0 i915.enable_rc6=0 i915.enable_psr=0 i915.nuclear_pageflip=1 i915.enable_guc_loading=1 i915.enable_guc_submission=1 i915.disable_power_well=0 acpi_osi=Linux acpi_osi="!Windows 2012" loglevel=3 rd.systemd.show_status=auto rd.udev.log-priority=3' >> /boot/loader/entries/antergos-fallback.conf
```

# Bootloader defaults
```
echo "default antergos" > /boot/loader/loader.conf
echo "timeout 0" >> /boot/loader/loader.conf
echo "editor  0" >> /boot/loader/loader.conf
```

# Update bootloader
```
bootctl update
```