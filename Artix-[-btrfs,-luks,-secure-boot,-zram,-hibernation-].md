### Before starting
* It's assumed that the machine is connected through ethernet. If not refer to a guide to connect through wifi.

### 1. Pre-Installation
**Set Keymap & Sync Time**
```bash
loadkeys mod-dh-iso-us
rc-service ntpd start
```

### 2. Partitioning the disk
`cfdisk /dev/sda`
* 1G EFI partition `/dev/sda1`
* Remainder of the space for the root partition `/dev/sda2`

**Root partition**
```bash
cryptsetup luksFormat /dev/sda2
cryptsetup luksOpen /dev/sda2 cryptroot
mkfs.btrfs /dev/mapper/cryptroot

mount /dev/mapper/cryptroot /mnt

cd /mnt
btrfs subvolume create @
btrfs subvolume create @home
btrfs subvolume create @swap
cd ~
umount /mnt

mount -o noatime,compress=zstd,subvol=@ /dev/mapper/cryptroot /mnt
mkdir /mnt/home
mkdir /mnt/swap
mount -o noatime,compress=zstd,subvol=@home /dev/mapper/cryptroot /mnt/home
mount -o noatime,subvol=@swap /dev/mapper/cryptroot /mnt/swap
```

**EFI partition**
```bash
mkdir /mnt/efi
mkfs.fat -F 32 /dev/sda1
mount /dev/sda1 /mnt/efi
``

### 3. Bootstrap installation
```bash
basetrap /mnt $()
```

### 5. Generate the fstab
```bash
fstabgen -U /mnt >> /mnt/etc/fstab
```

---

# 6. Finalize install
```bash
artix-chroot /mnt
```

### Swapfile Creation (Btrfs)
```bash
touch /swap/swapfile
chattr +C /swap/swapfile
btrfs property set /swap/swapfile compression none
fallocate -l 8G /swap/swapfile
chmod 600 /swap/swapfile
mkswap /swap/swapfile
swapon /swap/swapfile

# Add to fstab
echo "/swap/swapfile none swap defaults 0 0" >> /etc/fstab
```

### Network
```bash
nvim /etc/hostname # => artix
nvim /etc/hosts    # => 127.0.0.1 localhost | ::1 localhost | 127.0.1.1 artix.localdomain artix
nvim /etc/conf.d/hostname # => hostname='artix'
```

### Timezone & Locale
```bash
ln -sf /usr/share/zoneinfo/Europe/Brussels /etc/localtime
hwclock --systohc
nvim /etc/locale.gen # (uncomment locale)
locale-gen
```

### Changing tty keymaps
```bash
nvim /etc/conf.d/keymaps # => keymap="mod-dh-iso-us"
nvim /etc/vconsole.conf   # => KEYMAP=mod-dh-iso-us
```

### User creation
```bash
passwd
useradd -m -G wheel user
passwd user
EDITOR=nvim visudo # Uncomment %wheel
```

### Load needed kernel modules & Hooks
```bash
nvim /etc/mkinitcpio.conf
# => MODULES=(btrfs) 
# => HOOKS=(...block encrypt filesystems resume ...)
```

### UKI setup
```bash
su - user
mkdir -p /tmp/build && cd /tmp/build
git clone https://aur.archlinux.org/efistub-standalone.git .
makepkg -si
exit # Return to root
```

**Hibernation Offset & Cmdline**
```bash
mkdir -p /etc/cmdline.d
LUKS_UUID=$(blkid -s UUID -o value /dev/sda2)
ROOT_UUID=$(blkid -s UUID -o value /dev/mapper/cryptroot)
OFFSET=$(btrfs inspect-internal map-swapfile -r /swap/swapfile)

echo "cryptdevice=UUID=${LUKS_UUID}:cryptroot root=UUID=${ROOT_UUID} rootflags=subvol=@ resume=UUID=${ROOT_UUID} resume_offset=${OFFSET} rw quiet" > /etc/cmdline.d/root.conf
```

**Generate Image**
```bash
nvim /etc/mkinitcpio.d/linux.preset # => uncomment default_uki, comment default_image
mkdir -p /efi/EFI/Linux
mkinitcpio -P
efibootmgr --create --disk /dev/sda --part 1 --label Artix --loader '\EFI\Linux\arch-linux.efi' --unicode
```

### Enable services
```bash
rc-update add NetworkManager default
rc-update add elogind default
rc-update add ufw default
```

### Re-enable secure boot
```bash
sbctl status
sbctl create-keys
sbctl enroll-keys # -m if optionROM error
sbctl sign -s /efi/EFI/Linux/arch-linux.efi
```

### Security
```bash
passwd -l root
sudo ufw default allow outgoing
sudo ufw default deny incoming
sudo ufw enable
```