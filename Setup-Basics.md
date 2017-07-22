# Disable EXT4 journaling
```shell-script
tune2fs -o journal_data_writeback /dev/mapper/system
tune2fs -O ^has_journal /dev/mapper/system
e2fsck -f /dev/mapper/system
```

```shell-script
tune2fs -o journal_data_writeback /dev/mapper/data
tune2fs -O ^has_journal /dev/mapper/data
e2fsck -f /dev/mapper/data
```

# Enter chroot environment
```shell-script
mkdir /mnt/arch
mount /dev/mapper/system /mnt/arch
mount /dev/mapper/data /mnt/arch/data
mount /dev/sda1 /mnt/arch/boot
arch-chroot /mnt/arch
```

# Add LUKS keyfile for the secondary partition (change sdb1 if required)
```shell-script
dd bs=512 count=4 if=/dev/urandom of=/etc/lukskeyfile
chmod 600 /etc/lukskeyfile
cryptsetup luksAddKey /dev/sdb1 /etc/lukskeyfile
```

# Setup crypttab mappings (change sdb1 if required)
```shell-script
echo "# crypttab: mappings for encrypted partitions" > /etc/crypttab
echo "# <name>       <device>                                                   <password>              <options>" >> /etc/crypttab
echo "data           /dev/disk/by-uuid/`blkid -s UUID -o value /dev/sdb1`     /etc/lukskeyfile        luks,allow-discards" >> /etc/crypttab
echo "" >> /etc/crypttab
```

# Setup all fstab mount points (change sda1 if required)
```shell-script
echo "# /etc/fstab: static file system information." > /etc/fstab
echo "# <file system>          <mount point>   <type>  <options>                       <dump>  <pass>" >> /etc/fstab
echo "UUID=`blkid -s UUID -o value /dev/sda1`           /boot           vfat    defaults,rw,noatime,discard     0       0" >> /etc/fstab
echo "/dev/mapper/system       /               ext4    defaults,rw,relatime,barrier=0  0       1" >> /etc/fstab
echo "/dev/mapper/data         /documents      ext4    defaults,rw,relatime,barrier=0  0       2" >> /etc/fstab
echo "tmpfs                    /media          tmpfs   nodev,nosuid,size=1M            0       0" >> /etc/fstab
echo "" >> /etc/fstab
```

# Optimise makepkg configurations
```shell-script
sed -i '/^CFLAGS/c\CFLAGS="-march=native -O2 -pipe -fstack-protector-strong"' /etc/makepkg.conf
sed -i '/^CXXFLAGS/c\CXXFLAGS=\"${CFLAGS}\"' /etc/makepkg.conf
sed -i '/^#MAKEFLAGS/c\MAKEFLAGS="-j4"' /etc/makepkg.conf
sed -i "/^COMPRESSXZ/c\COMPRESSXZ=(xz -c -z - --threads=0)" /etc/makepkg.conf
sed -i "/^PKGEXT/c\PKGEXT='.pkg.tar.xz'" /etc/makepkg.conf
```

# Setup environment variables
```shell-script
echo "# Global environment variables - This file is parsed by pam_env module" > /etc/environment
echo "BROWSER=\"/usr/bin/firefox -private-window\"" >> /etc/environment
echo "EDITOR=/usr/bin/nano" >> /etc/environment
echo "" >> /etc/environment
echo "# QT5 application theming" >> /etc/environment
echo "QT_QPA_PLATFORMTHEME=qt5ct" >> /etc/environment
echo "" >> /etc/environment
echo "# Java environment variables" >> /etc/environment
echo "_JAVA_OPTIONS='-Dawt.useSystemAAFontSettings=on -Dswing.aatext=true -Dswing.defaultlaf=com.sun.java.swing.plaf.gtk.GTKLookAndFeel -Dswing.crossplatformlaf=com.sun.java.swing.plaf.gtk.GTKLookAndFeel -Dsun.java2d.opengl=true'" >> /etc/environment
echo "JAVA_HOME=/usr/lib/jvm/default" >> /etc/environment
echo "JRE_HOME=/usr/lib/jvm/default-runtime" >> /etc/environment
echo "" >> /etc/environment
echo "# Disable accessibility bridge" >> /etc/environment
echo "NO_AT_BRIDGE=1" >> /etc/environment
echo "" >> /etc/environment
```

# Customise en_GB locale
```shell-script
cd /usr/share/i18n/locales/
echo "" > en_GB
wget -q -O - https://raw.githubusercontent.com/wiki/craigacgomez/my_archlinux_pkgbuilds/Custom-en_GB-locale-for-US.md | sed 's/```//g' | tee /usr/share/i18n/locales/en_GB
localedef -i en_GB -f UTF-8 en_GB.UTF-8 -c
echo "#locale-gen - generates localisation files from templates" > /etc/locale.gen
echo "en_GB.UTF-8 UTF-8" >> /etc/locale.gen
echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen
echo "" >> /etc/locale.gen
locale-gen
echo "#locale.conf - Configuration file for locale settings" > /etc/locale.conf
echo "LANG=en_GB.UTF-8" >> /etc/locale.conf
echo "LANGUAGE=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_ADDRESS=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_COLLATE=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_CTYPE=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_IDENTIFICATION=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_MEASUREMENT=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_MESSAGES=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_MONETARY=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_NAME=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_NUMERIC=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_PAPER=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_TELEPHONE=en_GB.UTF-8" >> /etc/locale.conf
echo "LC_TIME=en_GB.UTF-8" >> /etc/locale.conf
echo "" >> /etc/locale.conf
```

# Set up Android (Google) udev rules
```shell-script
echo "SUBSYSTEM==\"usb\", ATTR{idVendor}==\"18d1\", MODE=\"0660\", GROUP=\"adbusers\"" > /etc/udev/rules.d/51-android.rules
echo "SUBSYSTEM==\"usb\", ATTR{idVendor}==\"18d1\", ATTR{idProduct}==\"4ee2\", SYMLINK+=\"android_adb\"" >> /etc/udev/rules.d/51-android.rules
echo "SUBSYSTEM==\"usb\", ATTR{idVendor}==\"18d1\", ATTR{idProduct}==\"d00d\", SYMLINK+=\"android_fastboot\"" >> /etc/udev/rules.d/51-android.rules
echo "" >> /etc/udev/rules.d/51-android.rules
chmod a+rx /etc/udev/rules.d/51-android.rules
```

# Set up shared storage udisks udev rules
```shell-script
echo "ENV{ID_FS_USAGE}==\"filesystem|other|crypto\", ENV{UDISKS_FILESYSTEM_SHARED}=\"1\"" > /etc/udev/rules.d/99-udisks2.rules
echo "" >> /etc/udev/rules.d/99-udisks2.rules
chmod a+rx /etc/udev/rules.d/99-udisks2.rules
```

# Use noop I/O scheduler
```shell-script
sed -i 's/deadline/noop/g' /etc/udev/rules.d/60-schedulers.rules
sed -i 's/cfq/noop/g' /etc/udev/rules.d/60-schedulers.rules
echo "" >> /etc/udev/rules.d/60-schedulers.rules
```

# Configure mkinitcpio (Intel graphics)
```shell-script
echo "# vim:set ft=sh" > /etc/mkinitcpio.conf
echo "MODULES=\"dm_mod dm_crypt intel_agp i915 ext4 aes_x86_64 sha256 sha512\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
echo "# BINARIES" >> /etc/mkinitcpio.conf
echo "BINARIES=\"\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
echo "# FILES" >> /etc/mkinitcpio.conf
echo "FILES=\"\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
echo "# HOOKS" >> /etc/mkinitcpio.conf
echo "HOOKS=\"base udev autodetect modconf block keyboard keymap encrypt filesystems fsck\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
echo "# COMPRESSION" >> /etc/mkinitcpio.conf
echo "COMPRESSION=\"gzip\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
echo "# COMPRESSION_OPTIONS" >> /etc/mkinitcpio.conf
echo "COMPRESSION_OPTIONS=\"\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
```

# Configure mkinitcpio (Nvidia graphics)
```shell-script
echo "# vim:set ft=sh" > /etc/mkinitcpio.conf
echo "MODULES=\"dm_mod dm_crypt nvidia nvidia_modeset nvidia_uvm nvidia_drm ext4 aes_x86_64 sha256 sha512\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
echo "# BINARIES" >> /etc/mkinitcpio.conf
echo "BINARIES=\"\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
echo "# FILES" >> /etc/mkinitcpio.conf
echo "FILES=\"\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
echo "# HOOKS" >> /etc/mkinitcpio.conf
echo "HOOKS=\"base udev autodetect modconf block keyboard keymap encrypt filesystems fsck\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
echo "# COMPRESSION" >> /etc/mkinitcpio.conf
echo "COMPRESSION=\"gzip\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
echo "# COMPRESSION_OPTIONS" >> /etc/mkinitcpio.conf
echo "COMPRESSION_OPTIONS=\"\"" >> /etc/mkinitcpio.conf
echo "" >> /etc/mkinitcpio.conf
```

# Install Linux-ck kernel
```shell-script
echo "" >> /etc/pacman.conf
echo "[repo-ck]" >> /etc/pacman.conf
echo "Server = http://repo-ck.com/\$arch" >> /etc/pacman.conf
echo "Server = http://repo-ck.com/\$arch" >> /etc/pacman.conf
echo "Server = http://repo-ck.com/\$arch" >> /etc/pacman.conf
echo "Server = http://repo-ck.com/\$arch" >> /etc/pacman.conf
echo "Server = http://repo-ck.com/\$arch" >> /etc/pacman.conf
echo "" >> /etc/pacman.conf
pacman-key -r 5EE46C4C && pacman-key --lsign-key 5EE46C4C
pacman -Syy
MARCH=$(gcc -march=native -Q --help=target | grep march | cut -d "=" -f 2 | tr -d '[:space:]')
rm -f help-dummy.o
pacman -R linux
pacman -S linux-ck-$MARCH linux-ck-$MARCH-headers
```

# Use GDM greeter instead of lightdm
```shell-script
systemctl disable lightdm.service
pacman -R lightdm-webkit2-greeter lightdm light-locker light-locker-settings gnome-shell-extension-status-menu-buttons xscreensaver
rm -rf /etc/lightdm
pacman -S gdm
systemctl enable gdm.services
```

# Apply custom fontconfig
```shell-script
wget -q -O - https://raw.githubusercontent.com/wiki/craigacgomez/my_archlinux_pkgbuilds/Custom-fontconfig.md | sed 's/```xml//g' | sed 's/```//g' | tee /etc/fonts/local.conf
```

# Customise bash environment
```shell-script
wget -q -O - https://raw.githubusercontent.com/wiki/craigacgomez/my_archlinux_pkgbuilds/Custom-BashRC.md | sed 's/```shell-script//g' | sed 's/```//g' | tee /root/.bashrc
wget -q -O - https://raw.githubusercontent.com/wiki/craigacgomez/my_archlinux_pkgbuilds/Custom-BashRC.md | sed 's/```shell-script//g' | sed 's/```//g' | tee /home/cgomez/.bashrc

echo "clear" >> /root/.bash_logout
echo "reset" >> /root/.bash_logout

echo "clear" >> /home/cgomez/.bash_logout
echo "reset" >> /home/cgomez/.bash_logout

echo "set show-all-if-unmodified on" >> /etc/inputrc
echo "" >> /etc/inputrc
echo "# History completion" >> /etc/inputrc
echo '"\e[A":history-search-backward' >> /etc/inputrc
echo '"\e[B":history-search-forward' >> /etc/inputrc
```

# Update mirrors
```shell-script
wget -q -O - https://raw.githubusercontent.com/wiki/craigacgomez/my_archlinux_pkgbuilds/Script-to-update-Arch-and-Antergos-mirrors.md | sed 's/```shell-script//g' | sed 's/```//g' | tee /usr/local/bin/update-mirrors
chmod a+rx /usr/local/bin/update-mirrors
update-mirrors
```

# Exit chroot and reboot
```shell-script
exit
reboot
```