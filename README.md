# Arch Linux Setup — Lenovo Legion 5 Pro (16ACH6H)

Personal reference for installing Arch Linux with full-disk encryption (LUKS on LVM),
KDE Plasma, and a gaming/streaming/retro-gaming stack on the Legion 5 Pro
(Ryzen 7 5800H / RTX 3070 Mobile).

**Primary references:**
- [Arch Wiki – Installation guide](https://wiki.archlinux.org/title/Installation_guide)
- [huntrar's LUKS-on-LVM + encrypted /boot + Secure Boot gist](https://gist.github.com/huntrar/e42aee630bee3295b2c671d098c81268)

## Contents
1. [Live environment & connectivity](#1-live-environment--connectivity)
2. [Disk partitioning & LUKS/LVM encryption](#2-disk-partitioning--lukslvm-encryption)
3. [Base install](#3-base-install)
4. [System configuration (chroot)](#4-system-configuration-inside-arch-chroot)
5. [Bootloader (GRUB + encrypted root)](#5-bootloader-grub--encrypted-root)
6. [First boot: users, pacman, mirrors](#6-first-boot--users-pacman-mirrors)
7. [Desktop environment (KDE Plasma)](#7-desktop-environment-kde-plasma)
8. [Fonts](#8-fonts)
9. [Audio (PipeWire + IEM hissing fix)](#9-audio-pipewire--iem-hissing-fix)
10. [Networking & firewall](#10-networking--firewall)
11. [GPU drivers](#11-gpu-drivers)
12. [AUR helper & extras](#12-aur-helper--extras)
13. [Security & backups](#13-security--backups)
14. [Gaming stack (Lutris/Wine/Proton)](#14-gaming-stack-lutriswineproton)
15. [Retro gaming (RetroArch/ES-DE/Skyscraper)](#15-retro-gaming-retroarches-deskyscraper)
16. [Game streaming (Sunshine/GOW-Wolf/Moonlight)](#16-game-streaming-sunshinegow-wolfmoonlight)
17. [Dotfiles (GNU Stow)](#17-dotfiles-gnu-stow)
18. [Misc tweaks](#18-misc-tweaks)
19. [Browser extensions](#19-browser-extensions)
20. [Open TODOs](#20-open-todos--not-yet-done)

---

## 1. Live environment & connectivity

```bash
# Wi-Fi (skip if using Ethernet)
iwctl
[iwd]# station wlan0 get-networks
[iwd]# station wlan0 connect <SSID>
[iwd]# exit

# Verify UEFI boot mode — should print 64
cat /sys/firmware/efi/fw_platform_size

# Sync the clock before anything else (avoids signature/TLS failures)
timedatectl set-ntp true
timedatectl
```

## 2. Disk partitioning & LUKS/LVM encryption
| # | Size | Code | Purpose |
|---|------|------|---------|
| 1 | 1 MiB | EF02 | BIOS boot (fallback) |
| 2 | 550 MiB | EF00 | EFI System Partition |
| 3 | rest | 8309 | LUKS container |
```bash
lsblk   # identify the disk — NVMe on the Legion 5 Pro

# gdisk /dev/nvme0n1
#   o                     -> new GPT table
#   n 1 [Enter] +1M ef02  -> BIOS boot partition (legacy fallback only)
#   n 2 [Enter] +550M ef00 -> EFI System Partition
#   n 3 [Enter] [Enter] 8309 -> Linux LUKS (rest of disk)
#   w
```

**LUKS Container** (2G swap / 150G root / rest home).
```bash
# LUKS1 if unlocking at the GRUB prompt itself — GRUB doesn't support LUKS2 + argon2id.
# (LUKS2 does work with GRUB 2.12+ if you force --pbkdf pbkdf2 instead of the argon2id default.)
cryptsetup luksFormat --type luks1 --use-random -s 512 -h sha512 -i 5000 /dev/nvme0n1p3
cryptsetup open /dev/nvme0n1p3 cryptlvm

# LVM on top of the opened container
pvcreate /dev/mapper/cryptlvm
vgcreate vg /dev/mapper/cryptlvm

lvcreate -L 2G   vg -n swap
lvcreate -L 150G vg -n root
lvcreate -l 100%FREE vg -n home

mkfs.ext4 /dev/vg/root
mkfs.ext4 /dev/vg/home
mkswap /dev/vg/swap

mount /dev/vg/root /mnt
mkdir /mnt/home && mount /dev/vg/home /mnt/home
swapon /dev/vg/swap

mkfs.fat -F32 /dev/nvme0n1p2
mkdir /mnt/efi && mount /dev/nvme0n1p2 /mnt/efi
```

> TPM 2.0 is present — worth trying `systemd-cryptenroll --tpm2-device=auto` post-install
> so the LUKS passphrase isn't needed on every trusted boot (not set up yet, see TODOs).

## 3. Base install

```bash
sudo systemctl enable vconsole.service

# -K initializes a fresh pacman keyring in the target instead of copying the host's —
# avoids weirdness if the live ISO's keyring/clock was off. (Confirmed against the real
# pacstrap man page, unlike the arch-chroot flag mentioned in the warning above.)
pacstrap -K /mnt base base-devel linux linux-zen linux-lts linux-headers \
  linux-zen-headers linux-lts-headers linux-firmware amd-ucode wget \
  lvm2 vi networkmanager

genfstab -U /mnt >> /mnt/etc/fstab
arch-chroot -S /mnt
```

## 4. System configuration (inside arch-chroot)

```bash
pacman -S terminus-font
```
`/etc/vconsole.conf`
```
KEYMAP=us
FONT=ter-132b
```
```bash
# Timezone
ln -sf /usr/share/zoneinfo/Asia/Kathmandu /etc/localtime
hwclock --systohc

# Locale — uncomment en_US.UTF-8 UTF-8 in /etc/locale.gen first
locale-gen
```
`/etc/locale.conf`
```
LANG=en_US.UTF-8
```
`/etc/hostname`
```
legion5pro
```
`/etc/hosts`
```
127.0.0.1 localhost
::1       localhost
127.0.1.1 legion5pro.localdomain legion5pro
```

Initramfs — `encrypt` and `lvm2` hooks, **order matters**:
`/etc/mkinitcpio.conf`
```
HOOKS=(base udev autodetect keyboard modconf block encrypt lvm2 filesystems fsck)
```
```bash
mkinitcpio -P
passwd   # root password
```

## 5. Bootloader (GRUB + encrypted root)

```bash
pacman -S grub efibootmgr
```
`/etc/default/grub`
```
GRUB_ENABLE_CRYPTODISK=y
GRUB_CMDLINE_LINUX_DEFAULT="quiet"
# Hardening practice to increase operating system security, prevent privilege escalation, and mitigate memory-disclosure vulnerabilities
#GRUB_CMDLINE_LINUX_DEFAULT="quiet lockdown=integrity init_on_alloc=1 init_on_free=1"
```
```
lockdown=integrity
Enables Linux kernel lockdown mode (integrity level).
Prevents kernel modification from userspace.
Disallows loading unsigned kernel modules.
Still allows reading kernel memory (unlike lockdown=confidentiality).
Commonly enforced automatically when Secure Boot is enabled.
This prevents rootkits and techniques that subvert the kernel interface.

init_on_alloc=1
Zero-initializes memory when it is allocated by the kernel.
Improves security by preventing data leakage.
Small performance cost.

init_on_free=1
Zero-initializes memory when it is freed.
Further reduces risk of use-after-free data exposure.
Additional performance overhead, mainly on memory-heavy workloads
```
```bash
blkid /dev/nvme0n1p3   # get the LUKS partition UUID
```
`/etc/default/grub`
```
GRUB_CMDLINE_LINUX="cryptdevice=UUID=<uuid-from-blkid>:cryptlvm root=/dev/vg/root"
```
```bash
grub-install --target=x86_64-efi --efi-directory=/efi
grub-mkconfig -o /boot/grub/grub.cfg
```

Optional — embed a keyfile so the passphrase is only asked once (at GRUB), not again
for initramfs:
```bash
mkdir /root/secrets && chmod 700 /root/secrets
head -c 64 /dev/urandom > /root/secrets/crypto_keyfile.bin
chmod 600 /root/secrets/crypto_keyfile.bin
cryptsetup luksAddKey -i 1 /dev/nvme0n1p3 /root/secrets/crypto_keyfile.bin
```
`/etc/mkinitcpio.conf`
```
FILES=(/root/secrets/crypto_keyfile.bin)
```
```bash
mkinitcpio -P
```
`/etc/default/grub` — append to `GRUB_CMDLINE_LINUX`:
```
cryptkey=rootfs:/root/secrets/crypto_keyfile.bin
```
```bash
grub-mkconfig -o /boot/grub/grub.cfg
chmod 700 /boot
# exit chroot
exit
# unmount partitions
umount -R /mnt
reboot
```

> **Secure Boot / Evil Maid hardening** (custom PK/KEK/db key enrollment, signed
> kernel+GRUB via pacman hooks) is documented in full in huntrar's gist — a bigger
> optional project, not repeated here. Worth doing once the base system is stable.

## 6. First boot — users, pacman, mirrors, packages

```bash
useradd -m -s /bin/bash -G wheel k
passwd k
sudo passwd -l root   # lock root login

sudo EDITOR=nano visudo
# uncomment: #%wheel ALL=(ALL) ALL -> %wheel ALL=(ALL) ALL
```

Enable multilib — uncomment in `/etc/pacman.conf`:
```ini
[multilib]
Include = /etc/pacman.d/mirrorlist
```
Also under `[options]`:
```ini
ParallelDownloads = 10
Color
VerbosePkgLists
```
```bash
sudo reflector --country 'United States',Singapore --age 24 --fastest 10 --threads $(nproc) \
  --save /etc/pacman.d/mirrorlist
```

```bash
# VLC and mpv-based smplayer
sudo pacman -S vlc vlc-plugins-all mpv smplayer

#Web Browser
sudo pacman -S firefox

# Utilities
sudo pacman -S sudo vi nano dialog bash-completion git ffmpegthumbs packagekit-qt5 gparted tldr drill grc bat gdu fastfetch rsync tree reflector

# System Monitor
sudo pacman -S btop atop iftop iotop powertop htop iotop sysdig s-tui perf wavemon lshw inxi mission-center acpi

# atuin -> cmd history, fzf -> fuzzy finder, stow -> dotfile management, eza -> ls
sudo pacman -S atuin fzf fish eza

# pacman 
sudo pacman pacman-contrib plocate

```

## 7. Desktop environment (KDE Plasma)

```bash
sudo pacman -S plasma kde-system-meta kde-graphics-meta kde-utilities-meta \
  plasma-login-manager ark
sudo systemctl enable plasma-login-manager NetworkManager
sudo pacman -S wl-clipboard wlr-randr
```

- **Yakuake → Ghostty**:
  Yakuake loses pane focus with multiple panes, and scrollback
  caps at 1000 lines with no clean per-profile fix. Switched to Ghostty, autostarted via
  *System Settings → Startup and Shutdown → Autostart* with `--initial-window=false`.
- Changed from sddm to plasma-login-manager(wayland based)
- Window decorations: *
  Appearance → Window Decorations* — no borders; add
  "Keep Below"/"Keep Above" to the titlebar button set.
- **Middle-click paste**:
  disabled globally via *Workspace → General Behavior*
  (covers native Wayland apps); `xmousepasteblock` (AUR) + a user systemd service
  handles XWayland apps (Discord etc.) — both stowed via dotfiles.
  `systemctl --user enable –now xmousepasteblock.service`
- **Battery Level**:
  *System Settings → Notifications → Configure for Applications... → Power Management → Show in do not disturb mode*
                                                                                                                                              *→ Power source connected/disconnected → Show a message in a pop-up*
                                                                                                                                                                                                                 *→ Unselect Play a sound*
  *System Settings → Power Management → On Battery → Change screen brightness → 10%*
                                                                  *→ Configure Advanced Settings… → Low Level → 55%*
                                                                                                                          *→ Critical Level → 10%*
                                                                                                                          *→ Select Battery Protection*

## 8. Fonts

```bash
sudo pacman -S noto-fonts noto-fonts-emoji noto-fonts-cjk noto-fonts-extra \
  ttf-croscore ttf-carlito ttf-caladea \
  ttf-bitstream-vera ttf-dejavu ttf-liberation ttf-opensans \
  ttf-cascadia-code ttf-jetbrains-mono-nerd \
  otf-font-awesome ttf-nerd-fonts-symbols awesome-terminal-fonts \
  tela-circle-icon-theme-all papirus-icon-theme
```
| Package | Why |
|---|---|
| `noto-fonts*` | Noto Fonts - Google's "No Tofu" project near-total Unicode/script coverage, incl. Devanagari; `-emoji` needed for colour emoji on Wayland/KDE, `-cjk` for Chinese/Japanese/Korean (~250MB), `-extra` for rarer scripts and weights |
| `ttf-croscore`, `ttf-carlito`, `ttf-caladea` | Metric-Compatible Microsoft Font Substitutes - Metrically-identical(same character widths and kerning) — open source substitutes for closed source Arial/Times New Roman/Courier New (Arimo/Tinos/Cousine - croscore by Google for Chrome OS) and Calibri/Cambria (carlito/caladea by SIL) — documents authored on Windows/Office reflow correctly |
| `ttf-bitstream-vera`, `ttf-dejavu`, `ttf-liberation`, `ttf-opensans` | Foundational TrueType - General-purpose fonts for broad Unicode coverage; serve as reliable fallbacks in browsers, document viewers, and desktop applications. ttf-bitstream-vera - The Vera family (sans, serif, mono), the original design that DejaVu was directly derived from; ttf-dejavu - Extends Bitstream Vera with much broader Unicode coverage, the most common Linux fallback font; ttf-liberation - Red Hat's metric-compatible Arial / Times New Roman / Courier New set, complements croscore since some apps(LibreOffice, etc.) request "Liberation *" by name; ttf-opensans - Google's humanist sans-serif; widely used in web UIs and application interfaces  |
| `ttf-cascadia-code`, `ttf-jetbrains-mono-nerd` | Monospace / Coding Fonts - Optimised for code readability at small sizes. Both are patched with the Nerd Font glyph set, which is required for terminal UIs Starship prompt, Neovim plugins, Fastfetch, file managers like lf/yazi, etc; ttf-cascadia-code - Microsoft's coding font; supports programming ligatures (-> => != etc. rendered as single glyphs); ttf-jetbrains-mono-nerd - JetBrains Mono with the full Nerd Font glyph set patched in; recommended as your terminal font  |
| `otf-font-awesome`, `ttf-nerd-fonts-symbols`, `awesome-terminal-fonts` | Icon & Symbol Fonts - Glyph and icon fonts consumed by web apps, KDE Plasma themes, and terminal tools. These are not for reading text, they provide symbol codepoints; otf-font-awesome - Font Awesome ≥7.0.0 dropped TTF upstream, OTF is now the correct format for desktop/system use (Waybar, KDE Plasma widgets, themes). The TTF package was replaced by woff2-font-awesome, which is a web delivery format unsuitable for system fonts; ttf-nerd-fonts-symbols - Nerd Font symbol block only, without a base font. Acts as a fallback/overlay when your terminal font is not itself a patched Nerd Font. Note: a full Nerd Font like ttf-jetbrains-mono-nerd already includes these glyphs, only add this if you want symbol coverage with a non-patched terminal font; awesome-terminal-fonts - Programming Languages Logos, GitHub Logos, etc.   |

## 9. Audio (PipeWire + IEM hissing fix)

```bash
sudo pacman -S pipewire pipewire-audio pipewire-alsa pipewire-pulse
```

Hissing on IEMs (confirmed fix — in use with a Moondrop Chu 2 USB-C):
`/etc/modprobe.d/audio-powersave.conf`
```
options snd_hda_intel power_save=0 power_save_controller=N
```
`/etc/tlp.conf`
```
SOUND_POWER_SAVE_ON_AC=0
SOUND_POWER_SAVE_ON_BAT=0
```
```bash
sudo tlp start
cat /sys/module/snd_hda_intel/parameters/power_save   # should read 0
```

## 10. Networking & firewall

```bash
sudo pacman -S networkmanager ufw ktorrent masscan wireshark-qt nmap tcpdump
```

UFW baseline — deny-by-default with an explicit outbound allow list:
```bash
sudo ufw reset
sudo ufw default deny incoming
sudo ufw default deny outgoing

sudo ufw allow out 53/tcp    comment 'DNS TCP'
sudo ufw allow out 53/udp    comment 'DNS UDP'
sudo ufw allow out 80/tcp    comment 'HTTP + pacman'
sudo ufw allow out 443/tcp   comment 'HTTPS + pacman + DoH'
sudo ufw allow out 443/udp   comment 'QUIC / HTTP3'
sudo ufw allow out 123/udp   comment 'NTP'
sudo ufw allow out 9418/tcp  comment 'Git protocol (AUR helpers)'
sudo ufw allow out 873/tcp   comment 'rsync (mirrors/AUR)'
sudo ufw allow out 853/tcp comment 'DNS over TLS'
sudo ufw allow KTorrent

sudo ufw logging on
sudo ufw logging high
sudo ufw enable
sudo ufw status verbose
#sudo ufw status numbered
```

LAN-scoped rules for Sunshine/Moonlight streaming (see §16):
```bash
sudo ufw allow from 192.168.1.0/24 to any port 47984 proto tcp comment 'Sunshine HTTPS'
sudo ufw allow from 192.168.1.0/24 to any port 47989 proto tcp comment 'Sunshine HTTP'
sudo ufw allow from 192.168.1.0/24 to any port 48010 proto tcp comment 'Sunshine RTSP'
sudo ufw allow from 192.168.1.0/24 to any port 47998 proto udp comment 'Sunshine video'
sudo ufw allow from 192.168.1.0/24 to any port 47999 proto udp comment 'Sunshine control'
sudo ufw allow from 192.168.1.0/24 to any port 48000 proto udp comment 'Sunshine audio'
sudo ufw allow from 192.168.1.0/24 to any port 48002 proto udp comment 'Sunshine mic'
sudo ufw allow from 192.168.1.0/24 to any port 5353  proto udp comment 'mDNS discovery'
```

MAC randomization — `/etc/NetworkManager/conf.d/wifi_rand_mac.conf`:
```ini
[device-mac-randomization]
wifi.scan-rand-mac-address=yes

[connection-mac-randomization]
ethernet.cloned-mac-address=random
wifi.cloned-mac-address=random
```

DNS — dnscrypt-proxy with DNSSEC:
```bash
sudo pacman -S dnscrypt-proxy
```
`/etc/resolv.conf`
```
nameserver ::1
nameserver 127.0.0.1
options edns0
```
```bash
sudo chattr +i /etc/resolv.conf   # lock it (chattr -i to unlock, e.g. before WARP)
```
`/etc/dnscrypt-proxy/dnscrypt-proxy.toml`
```
require_dnssec = true
```
```bash
sudo systemctl enable --now dnscrypt-proxy.service
dig +short txt debug.opendns.com
```

Cloudflare WARP (remember `chattr -i /etc/resolv.conf` first):
```bash
yay -S cloudflare-warp-bin
sudo systemctl enable --now warp-svc
sudo warp-cli register
curl https://www.cloudflare.com/cdn-cgi/trace   # should show warp=on
# sudo warp-cli connect
# sudo warp-cli status
# sudo warp-cli disconnect
# ipleaks.net
```

## 11. GPU drivers

```bash
# AMD (open source)
sudo pacman -S mesa lib32-mesa vulkan-radeon lib32-vulkan-radeon amdgpu_top \
  libva-mesa-driver mesa-utils glu lib32-glu

# NVIDIA (open kernel modules, DKMS for multiple kernels)
sudo pacman -S nvidia-open-dkms nvidia-utils lib32-nvidia-utils nvidia-settings nvtop \
  libva-nvidia-driver opencl-nvidia lib32-opencl-nvidia opencl-headers libvdpau libxnvctrl

sudo pacman -S vulkan-icd-loader lib32-vulkan-icd-loader vdpauinfo libva-utils
vainfo && vdpauinfo
```

Remove `nouveau` from initramfs — `/etc/mkinitcpio.conf`: `HOOKS=(kms)` → `HOOKS=()`,
then `sudo mkinitcpio -P` 

Confirm modesetting:
```bash
cat /sys/module/nvidia_drm/parameters/modeset   # should read Y
```
Power daemon — RTX 3070 TGP is 140W total (125W base, 15W dynamic boost), capped at
115W without it:
```bash
sudo systemctl enable --now nvidia-powerd
```

Known driver issues already resolved — worth re-applying on a fresh install:
- **NVDEC power draw**: pin with `CUDA_DISABLE_PERF_BOOST=1` (needs driver ≥580.105.08),
  set in `~/.config/environment.d/nvidia-perf-boost.conf` and `/etc/environment`.
- **HDR washes out on the eDP panel**: this is [drm/amd#3200](https://gitlab.freedesktop.org/drm/amd/-/issues/3200) — amdgpu Display
  Core isn't programming the CRTC color pipeline (DEGAMMA_LUT/CTM/GAMMA_LUT stay
  blob=0). No kernel/driver fix yet; workaround is KDE 6.7's software color management
  in KWin ("Prefer color accuracy") with an ICC profile.

ICC profile (Lenovo panel calibration):
```bash
# **https://laptopwiki.eu/laptopwiki/guides/lenovo/legion\_display\
# If you want to download ICC profiles manually, replace the YYYY with your model and replace the XXXXXXXX with your serial number.**
# https://supportapi.lenovo.com/ColorCalibration/GetFileBySn?sn=1SYYYYXXXXXXXX
# https://supportapi.lenovo.com/ColorCalibration/GetFileBySn?sn=1S82JQAB22E2WQ

# To remove "yellow tint"/"factory warm" and change the screen to blue/cool whitepoint. 
# iccvcgt is a command-line tool included in the Argyll CMS color management system. Its primary function is to extract or insert the video card gamma table (vcgt) calibration tag from or into an ICC color profile.
# Extract: iccvcgt -x profile.icm curves.cal
iccvcgt -x TPLCD_1609_Default.icm default.cal
# Change the VCGT Lookup Table in default.cal Using D85 as reference
# Insert: iccvcgt -i inprofile.icm curves.cal outprofile.icm
iccvcgt -i TPLCD_1609_REC709.icm default.cal calibrated.icm

# Convert the icm to xml for easy editing
iccToXml BIN_ICC_PROFILE.icm XML_ICC_PROFILE.xml   
# copy the vcgt tag into the XMLs of ICC profiles
iccFromXml XML_ICC_PROFILE_VCGT_TAG.xml calibrated.icm
```

AMD GPU manual power/clock tuning (not persistent — needs a systemd unit if kept):
```bash
echo "manual" | sudo tee /sys/class/drm/card1/device/power_dpm_force_performance_level
cat /sys/class/drm/card1/device/pp_power_profile_mode
# 1 3D_FULL_SCREEN / 3 VIDEO / 4 VR / 5 COMPUTE / 6 CUSTOM
echo "3" | sudo tee /sys/class/drm/card1/device/pp_power_profile_mode
cat /sys/class/drm/card1/device/pp_dpm_*   # dcefclk / fclk / mclk / pcie / sclk / socclk
#pp_dpm_dcefclk  pp_dpm_fclk     pp_dpm_mclk     pp_dpm_pcie     pp_dpm_sclk     pp_dpm_socclk
#Display Engine Clock Frequency
#Infinity Fabric Clock
#Memory Clock
#PCIe Speed and Link Width
#Shader Clock
#System on Chip Clock
echo "7" | sudo tee /sys/class/drm/card0/device/pp_dpm_sclk
# Allow only the three highest GPU P-states:
echo "5 6 7" > /sys/class/drm/card0/device/pp_dpm_sclk
# To set the allowed maximum power consumption of the GPU to e.g. 50 Watts, run:
echo 50000000 > /sys/class/drm/card0/device/hwmon/hwmon0/power1_cap
```

Firefox on NVIDIA (VA-API):
```bash
#https://github.com/elFarto/nvidia-vaapi-driver/#firefox
NVD_BACKEND=direct LIBVA_DRIVER_NAME=nvidia MOZ_DISABLE_RDD_SANDBOX=1 firefox
```

## 12. AUR helper & extras

`/etc/makepkg.conf`
```
MAKEFLAGS="-j$(nproc)"
OPTIONS=(strip docs !libtool !staticlibs emptydirs zipman purge !debug lto)
```
```bash
git clone https://aur.archlinux.org/yay-bin.git && cd yay-bin && makepkg -si

#KDE Plasma Widget Optimus GPU Switcher (envycontrol)
yay -S google-chrome vk-hdr-layer-kwin6-git envycontrol pwvucontrol furmark
yay -S uv espeak-ng   # TTS: uv (Python package/project manager), espeak-ng (engine)
```

Stress testing:
```bash
sudo pacman -S stress-ng
# --cpu 0 - use all cores, --cpu-method matrixprod - heavy (matrix product/multiplication) floating-point load
stress-ng --cpu 0 --cpu-method matrixprod --timeout 5m
# Furmark Graphics Test: FurMark (VK) ->Vulkan, Screen Resolution, Fullscreen, Artifact Scanner
```

## 13. Security & backups

```bash
# https://wiki.archlinux.org/title/ClamAV
# https://wiki.archlinux.org/title/Rkhunter
# unhide optional dependency for rkhunter
sudo pacman -S clamav rkhunter unhide

sudo systemctl enable --now clamav-daemon
sudo freshclam
# scan --multiscan use multi cores 
-r/--recursive(folder inside folders), --bell beep if infected file, -i/--infected show only infected files
sudo clamdscan --multiscan --fdpass -r --bell -i /home /tmp /var/tmp
# To scan Everything
# sudo clamdscan --multiscan --fdpass -r -i --bell --exclude-dir="^/proc" --exclude-dir="^/sys" --exclude-dir="^/dev" --exclude-dir="^/snap" /

# propupd stands for "Property Update" (or "Properties Update").
# Calculates and saves hash values (like SHA-256 or MD5) for system binaries and configuration files, setting new baseline of "known-good" and safe configuration.
sudo rkhunter --propupd
sudo rkhunter --update
# --sk skip keypress/prompts
sudo rkhunter --check --sk
sudo grep -i warning /var/log/rkhunter.log
```

```bash
# https://madaidans-insecurities.github.io/
# https://madaidans-insecurities.github.io/guides/linux-hardening.html
sudo nano /etc/sysctl.d/99-hardening.conf
kernel.yama.ptrace_scope = 2
kernel.kptr_restrict = 2
kernel.perf_event_max_sample_rate = 1
kernel.perf_cpu_time_max_percent = 1
net.core.bpf_jit_harden = 2
fs.suid_dumpable = 0

sudo nano /etc/default/grub
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 lockdown=integrity init_on_alloc=1 init_on_free=1 page_alloc.shuffle=1 randomize_kstack_offset=on vsyscall=none slab_nomerge"
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
```

etckeeper — version control for `/etc`:
```bash
sudo pacman -S etckeeper
cd /etc && sudo etckeeper init
sudo git config --global user.email "13137797+mahakal@users.noreply.github.com"
sudo git config --global user.name "mahakal"
sudo etckeeper commit "first commit"
```

Backups:
```bash
sudo pacman -S timeshift
sudo timeshift-gtk   # rsync mode, vg-home target, daily snapshots, keep 5
sudo pacman -S pika-backup   # Borg, /home — needs external/remote storage
```

Not yet set up, worth evaluating: AIDE, Suricata/Snort, Copyparty, USBGuard, Lynis,
chkrootkit.

## 14. Gaming stack (Lutris/Wine/Proton)

```bash
sudo pacman -S lutris vkd3d lib32-vkd3d gamemode lib32-gamemode \
  wine winetricks wine-mono wine-gecko xorg-xgamma umu-launcher \
  innoextract python-pefile mangohud lib32-mangohud goverlay

yay -S protonup-qt   # GE-Proton downloads — Lutris doesn't bundle one

sudo usermod -aG gamemode $USER
wget https://raw.githubusercontent.com/FeralInteractive/gamemode/master/example/gamemode.ini
sudo mv gamemode.ini /usr/share/gamemode/gamemode.ini
systemctl --user enable --now gamemoded
```

Wine/Proton optional dependencies:
```bash
sudo pacman -S --needed alsa-lib alsa-plugins dosbox ffmpeg gnutls \
  gst-plugins-good gst-plugins-bad gst-plugins-ugly gst-plugins-base gst-plugins-base-libs \
  gstreamer libgphoto2 libpulse libusb libxcomposite libxinerama opencl-icd-loader \
  pcsclite perl sane sdl2 v4l-utils libultrahdr libwmf

sudo pacman -S --needed lib32-alsa-lib lib32-alsa-plugins lib32-gnutls lib32-libpulse \
  lib32-libusb lib32-libxcomposite lib32-libxinerama lib32-opencl-icd-loader \
  lib32-pcsclite lib32-sdl2 lib32-v4l-utils lib32-libsamplerate lib32-speexdsp

sudo pacman -S --needed gst-plugin-va gst-libav
sudo pacman -S vulkan-virtio lib32-vulkan-virtio vulkan-mesa-layers lib32-vulkan-mesa-layers
sudo pacman -S python-vdf lib32-vulkan-icd-loader

# 32-bit compat libraries
sudo pacman -S --needed lib32-wayland lib32-pipewire lib32-libxrandr lib32-libxcursor \
  lib32-libxi lib32-glu lib32-gnutls lib32-libldap lib32-mpg123 lib32-openal \
  lib32-v4l-utils lib32-libpulse lib32-alsa-plugins lib32-libxcomposite lib32-libxinerama \
  lib32-ncurses lib32-libxml2 lib32-freetype2 lib32-libpng lib32-sdl2 \
  lib32-mesa lib32-vulkan-radeon lib32-nvidia-utils
```

`/etc/environment`:
```
PROTON_ENABLE_WAYLAND=1       # native Wayland instead of XWayland — lower latency
PROTON_DXVK_LOWLATENCY=1      # CachyOS Proton only
CUDA_DISABLE_PERF_BOOST=1     # stops elevated idle power draw on NVIDIA HW video decode
```
Also worth trying: `proton-cachyos` / `wine-cachyos` — see the
[CachyOS gaming config docs](https://wiki.cachyos.org/configuration/gaming/#proton-cachyos).

Disable mouse acceleration; sanity-check the HUD with `MANGOHUD=1 vkcube`.

## 15. Retro gaming (RetroArch/ES-DE/Skyscraper)

```bash
sudo pacman -S libretro   # GUI + cores + shaders + assets + overlays + core info
yay -S rpcs3-bin emulationstation-de shadps4 skyscraper-git
sudo pacman -S 7zip   # PS3 ISO extraction
```

ROM sources: [TopRoms](https://github.com/cdahmedeh/TopRoms), [tiny-best-set-go](https://archive.org/details/tiny-best-set-go), r/Roms platform packs.

Library layout: ROMs in `~/ROMs/`, media in `~/ES-DE/downloaded_media/`, gamelists in
`~/ES-DE/gamelists/`; folder names resolved against a `platforms_idmap.csv` (e.g.
`megadrive/` not `genesis/`); ROMs renamed to No-Intro/Redump via `igir --dir-mirror`.

Scraping (fish shell):
```fish
set platforms amiga amstradcpc arcade atari800 atari2600 atari7800 atarilynx \
  c64 coleco dos gamegear gb gba gbc megadrive intellivision mastersystem msx neogeo nes \
  ngp videopac pcengine pcenginecd psx scummvm sega32x segacd sg-1000 snes vectrex \
  virtualboy wonderswan x68000 zxspectrum

for sky_platform in $platforms
  Skyscraper --flags videos,miximages,fanarts,backcovers,unattend,onlymissing \
    --region wor,us,eu,jp -lang en -u <user>:<password> -f esde \
    -s screenscraper -p $sky_platform
end

# generate ES-DE gamelists (relative ROM paths), same for loop as above with this command:
Skyscraper -p $sky_platform -f esde --flags relative
```

Permissions fix (system install, GUI errors due to ownership):
```bash
sudo chown -R $USER:$USER /usr/share/retroarch /usr/share/libretro /usr/lib/libretro
```

Neo Geo manual scan: content dir → Neo Geo folder, system name "SNK - Neo Geo",
default core "Arcade (Final Burn Neo)".

ES-DE theme shortlist: Art Book Next, EpicNoir Revisited, Artflix Revisited.

## 16. Game streaming (Sunshine/GOW-Wolf/Moonlight)

```bash
sudo pacman -S moonlight-qt
```
`/etc/pacman.conf`
```ini
[lizardbyte]
SigLevel = Optional
Server = https://github.com/LizardByte/pacman-repo/releases/latest/download

[lizardbyte-beta]
SigLevel = Optional
Server = https://github.com/LizardByte/pacman-repo/releases/download/beta
```
```bash
sudo pacman -Syyu
sudo pacman -S sunshine
sudo setcap cap_sys_nice,cap_sys_admin+p /usr/bin/sunshine
systemctl --user daemon-reload
systemctl --user enable --now app-dev.lizardbyte.app.Sunshine.service
# web config: https://localhost:47990
```

Streams to the living room TV and phone via Moonlight. UFW rules in §10.
Virtual display via an [EDID builder](https://edid.build/) on HDMI-A-1/NVIDIA([writeup](https://www.azdanov.dev/articles/2025/how-to-create-a-virtual-display-for-sunshine-on-arch-linux)).
Per-app `apps.json` streaming profiles (720p/1080p for TV, 2400×1080 portrait for
mobile). KWin window rules route displays; gamescope launches games; `loginctl` hooks
handle session lock/unlock.

**Games-on-Whales (Wolf)** — containerized ES-DE/Steam with NVIDIA GPU passthrough,
in progress: [quickstart](https://games-on-whales.github.io/wolf/stable/user/quickstart.html),[manual NVIDIA config](https://games-on-whales.github.io/wildlife/apps/es-de/) (until the NVIDIA Container Toolkit path is stable). 
TOML app configs per container, translated to standalone `docker run` for debugging. 
Known gotchas: NVIDIA driver volume at
`/usr/nvidia` needs `/dev/nvidiactl`, `/dev/nvidia0` etc. char devices; bind mounts under
`/home/retro/` get shadowed by Wolf's own home mount; `gamelist.xml` needs
host-absolute paths converted to `./`-relative (fish `sed` loop); udev rules keep
gamepad input from leaking into the host KDE session.
To stop etckeeper from tracking wolf add wolf/ in /etc/.gitignore

Realtime audio priority:
```bash
sudo pacman -S realtime-privileges
sudo gpasswd -a $USER realtime
```
Bluetooth:
```bash
sudo pacman -S bluez bluez-utils blueman
sudo systemctl enable --now bluetooth
```

## 17. Dotfiles (GNU Stow)

```bash
sudo pacman -S stow
# Move .dotfiles that need to be stowed inside ~/.dotfiles, ~/.dotfiles mirrors $HOME's directory structure
# e.g. move ~/.bashrc -> ~/.dotfiles/.bashrc, ~/.config/retroarch/retroarch.conf -> ~/.dotfiles/.config/retroarch/retroarch.conf
# mkdir ~/.dotfiles/.config/retroarch
# mv ~/.config/retroarch/retroarch.conf ~/.dotfiles/.config/retroarch/
#
# Below cmd symlink all files in dir to target dir 
# stow –dir=~/.dotfiles –target=~/ . or
# stow -d ~/.dotfiles -t ~/  . or
# stow . -> inside the .dotfiles, .dotfiles parent becomes the target
#
# to symlink the files ~/.bashrc -> ~/.dotfiles/.bashrc
cd ~/.dotfiles
stow .
```
Also stows: xmousepasteblock service, Ghostty config, retroarch/es-de configs, etc.

## 18. Misc tweaks

- **Boot messages stay on tty1** — `getty@tty1` already passes `--noclear`, but systemd
  still clears the screen first:
  ```bash
  sudo mkdir /etc/systemd/system/getty@tty1.service.d
  ```
  `/etc/systemd/system/getty@tty1.service.d/noclear.conf`
  ```ini
  [Service]
  TTYVTDisallocate=no
  ```
- SSD/thin-provisioned storage trim:
```bash
To verify TRIM support, run:
lsblk --discard
And check the values of DISC-GRAN (discard granularity) and DISC-MAX (discard max bytes) columns. Non-zero values indicate TRIM support.
#https://wiki.archlinux.org/title/Solid_state_drive#TRIM

/etc/default/grub
# append :allow-discards to cryptdevice=UUID=1234-5678:cryptlvm
GRUB_CMDLINE_LINUX_DEFAULT=cryptdevice=...:cryptlvm:allow-discards
sudo grub-mkconfig -o /boot/grub/grub.cfg

sudo systemctl enable fstrim.timer
```
- Battery (TLP):
  ```bash
  sudo pacman -S tlp tlp-rdw
  sudo systemctl enable tlp.service
  # TLP Uses NM-Dispatcher for turning on/off Network Devices
  sudo systemctl enable NetworkManager-dispatcher.service
  # Mask the service so there is no conflict between systemd-radiofrequencykill and tlp
  sudo systemctl mask systemd-rfkill.service systemd-rfkill.socket
  ```
- Clean pacman cache: `sudo pacman -Sc`
- Increase cursor size: *System Settings → Appearance → Cursors*.
- GPU Passthrough
 ```bash
#Dynamic Mode and iommu should be enabled in bios with Hybrid Mode
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 iommu=pt"

#softdependency directive to load `vfio-pci` before the listed module
printf '%s\n' \
  'softdep nvidia pre: vfio-pci' \
  'softdep nvidia_drm pre: vfio-pci' \
  'softdep nvidia_modeset pre: vfio-pci' \
  'softdep nvidia_uvm pre: vfio-pci' \
  'softdep nouveau pre: vfio-pci' \
  'softdep snd_hda_intel pre: vfio-pci' \
  'options vfio-pci ids=10de:24dd,10de:228b disable_idle_d3=1' \
  | sudo tee /etc/modprobe.d/vfio.conf

#In docker compose
# For RDP(KRDC) and Sunshine/Moonlight(Windows Virtual Driver Control and the related Virtual Display Driver and VB-CABLE Virtual Audio Driver). Can also consider Looking Glass (frame relay tool).
VGA: "none"

#Creates a virtual PCIe root port and passes through the GPU (01:00.0) and its HDMI audio (01:00.1) as a multifunction device
ARGUMENTS: "-device pcie-root-port,id=pcie.1,bus=pcie.0,addr=1c.0,slot=1,chassis=1,multifunction=on -device vfio-pci,host=0000:01:00.0,bus=pcie.1,addr=00.0,multifunction=on -device vfio-pci,host=0000:01:00.1,bus=pcie.1,addr=00.1"

devices:
      - /dev/kvm
      - /dev/net/tun
      - /dev/vfio/vfio
      - /dev/vfio/11

## VFIO GPU passthrough requires pining(locking) all the VM's guest RAM in host memory for DMA, exceeding Docker's default 64KB memlock limit
ulimits:
      memlock:
        soft: -1
        hard: -1

ports:
  - 8006:8006
  - 3389:3389/tcp
  - 3389:3389/udp
  # Sunshine Streaming Ports
  # Sunshine Streaming Ports
  - 47984-47990:47984-47990/tcp
  - 48010:48010/tcp
  - 47998-48000:47998-48000/udp
  - 48002:48002/udp
  - 48010:48010/udp
```
- Freeing Nvidia from Kwin
~/.config/environment.d/kwin.conf
KWIN_DRM_DEVICES=/dev/dri/card1
KWIN_RENDER_NODES=/dev/dri/renderD128
~/.config/systemd/user/plasma-kwin_wayland.service.d/egl.conf
[Service]
Environment="__EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/50_mesa.json"

## 19. Browser extensions

**Chrome**: Chrono Download Manager, Control Panel for YouTube, Windscribe, Grammarly,
Proton Pass, Session Buddy, uBlock Origin Lite, Video Speed Controller.
**Firefox**: Windscribe, Tab Session Manager, uBlock Origin Lite, Video Speed
Controller. DNS-over-HTTPS enabled in both.

## 20. Open TODOs / not yet done

- [ ] `systemd-cryptenroll --tpm2-device=auto` to skip the LUKS passphrase on trusted boots
- [ ] Secure Boot custom key enrollment + signed kernel/GRUB (see huntrar's gist)
- [ ] Systemd Service and timer for weekly clamdscan and rkhunter
- [ ] https://madaidans-insecurities.github.io/guides/linux-hardening.html
- [ ] Finish Wolf/GOW container passthrough (NVIDIA Container Toolkit once it's stable)
- [ ] Evaluate AIDE / Suricata / USBGuard / Lynis / chkrootkit
- [ ] pfSense or OpenWrt on the secondary router for full LAN device visibility
