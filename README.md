<div align="center">

# 🐧 Arch Linux Post-Install & Troubleshooting Log 🚀
### *From a Fresh Physical Drive Install to a Lightweight XFCE + BlackArch Workstation*

<sub>*Hardware: ASUS Intel Atom Z36xxx/Z37xxx (Bay Trail) • Dual-Boot Setup (`sda1` EFI / `sda2` Arch / `sda5` Linux Mint) • HDD Storage • 1,249 Packages Installed*</sub>

</div>

---

## 📖 Overview

This repository documents **every single problem encountered** right after installing **Arch Linux** onto a physical hard drive, **how each issue was diagnosed and solved**, and the **final complete post-install script** at the end.

---

## 🛠️ Every Problem Encountered & How We Solved It

### 1️⃣ Missing Kernel & Blank `/etc/fstab` (`vmlinuz-linux` Not Readable)
* **❌ Problem:** Running `sudo pacman -Syu` and installing Intel microcode failed with:
  `==> ERROR: Invalid option -k -- '/boot/vmlinuz-linux' must be readable`
* **🔍 Root Cause:** `lsblk -f` and `cat /etc/fstab` showed that `/etc/fstab` was completely empty and the EFI System Partition (`/dev/sda1`, left over from an old Windows install) was never mounted to `/boot`.
* **✅ Solution:** Verified `vmlinuz-linux` lived on `/dev/sda1`, removed the stray `intel-ucode.img` from the unmounted `/boot` directory, mounted `/dev/sda1`, generated persistent UUID mounts with `genfstab`, and rebuilt both the unified kernel image and GRUB config:
  ```bash
  sudo rm /boot/intel-ucode.img
  sudo mount /dev/sda1 /boot
  sudo pacman -S --needed arch-install-scripts
  genfstab -U / | sudo tee /etc/fstab
  sudo mkinitcpio -P
  sudo grub-mkconfig -o /boot/grub/grub.cfg
  ```

---

### 2️⃣ Literal Placeholder Typo (`Can't lookup blockdev: /dev/sdaX`)
* **❌ Problem:** Running `sudo mount /dev/sdaX /boot` threw `fsconfig() failed: /dev/sdaX: Can't lookup blockdev`.
* **🔍 Root Cause:** Typed the placeholder `sdaX` literally instead of the actual EFI partition `sda1`.
* **✅ Solution:** Replaced `sdaX` with `/dev/sda1` and confirmed persistent UUIDs (`579c1186...` for `/` and `75A2-8B47` for `/boot`) inside `/etc/fstab`.

---

### 3️⃣ Running Package Names as Commands & Missing `-S` Flag
* **❌ Problem:** Typing `mesa` returned `bash: mesa: command not found`, and `sudo pacman vulkan-intel` returned `error: no operation specified`.
* **🔍 Root Cause:** Packages must be installed using `pacman -S`. Furthermore, `lspci -k` confirmed an **Intel Atom Bay Trail (`i915`)** GPU, which uses OpenGL (`mesa`) and VA-API (`libva-intel-driver`) rather than Vulkan.
* **✅ Solution:** Installed the exact hardware-matched graphics and audio stack:
  ```bash
  sudo pacman -S --needed mesa libva-intel-driver pipewire pipewire-pulse wireplumber
  ```

---

### 4️⃣ `pacman` Group Selection Prompts (`error: invalid number: all`)
* **❌ Problem:** When installing `xfce4`, typing `all` or `default` at `Enter a selection (default=all):` threw `error: invalid number`.
* **🔍 Root Cause:** `pacman` expects numbers or an **empty `Enter` keystroke** to select the default option.
* **✅ Solution:** Pressed `Enter` on a blank line for `xfce4`, `xfce4-goodies`, and `qt6-multimedia-backend` (`default=1` for `qt6-multimedia-ffmpeg`).

---

### 5️⃣ Display Manager Conflict (`LightDM` vs. Pre-installed `SDDM`)
* **❌ Problem:** Attempted to enable `lightdm` while `sddm` was already enabled from the base installation.
* **🔍 Root Cause:** Only one display manager can own the graphical login service at a time.
* **✅ Solution:** Kept the working **SDDM** login manager, enabled `NetworkManager`, and selected **Xfce Session** in the SDDM session dropdown upon reboot.

---

### 6️⃣ Cloning `yay` (Wrong URL, Slow Compilation & `sudo` Root Ownership)
* **❌ Problem:**
  1. `git clone https://archlinux.org` failed (`repository not found`) because `aur.` and `/yay-bin.git` were missing.
  2. Running `sudo git clone` inside `/home` created a root-owned folder, which `makepkg` refuses to build inside.
* **🔍 Root Cause:** AUR packages live under `https://aur.archlinux.org/<pkg>.git`, and `makepkg` must always run as a normal user inside `~` (`/home/blackcat`). Using `yay-bin` also avoided compiling Go from source on an Intel Atom CPU.
* **✅ Solution:**
  ```bash
  sudo rm -rf /home/yay-bin
  cd ~
  git clone https://aur.archlinux.org/yay-bin.git
  cd yay-bin && makepkg -si && cd ~ && rm -rf yay-bin
  ```

---

### 7️⃣ SSD TRIM vs. Mechanical Hard Drive (HDD) Maintenance
* **❌ Problem:** Needed equivalent maintenance for a spinning HDD instead of `fstrim.timer` (which is strictly for SSDs).
* **🔍 Root Cause:** HDDs overwrite magnetic sectors directly and `ext4` prevents fragmentation automatically, making TRIM unnecessary.
* **✅ Solution:** Installed `smartmontools` for drive health checks and enabled weekly `paccache.timer` cleanup so cached package archives don't fill up the HDD:
  ```bash
  sudo pacman -S --needed smartmontools pacman-contrib
  sudo smartctl -H /dev/sda
  sudo systemctl enable --now paccache.timer
  ```

---

### 8️⃣ BlackArch `strap.sh` Download & Duplicate Mirror `404` Error
* **❌ Problem:**
  1. `chmod +x strap.sh` failed (`No such file or directory`) because `curl -O` didn't follow redirects or lacked the full script path.
  2. Syncing BlackArch returned `error: failed retrieving file 'blackarch.db' from rwth-aachen.de : 404`.
* **🔍 Root Cause:** An older broken `[blackarch]` block (`Server = https://rwth-aachen.de`) sat above the real RWTH Aachen Halifax mirror in `/etc/pacman.conf`, and `pacman` always stops at the first matching repo entry.
* **✅ Solution:** Removed the duplicate `[blackarch]` block in `/etc/pacman.conf`, kept only `Server = https://ftp.halifax.rwth-aachen.de/blackarch/$repo/os/$arch`, and synced cleanly with `sudo pacman -Syu`.

---

### 9️⃣ Missing `steghide` Target & Multi-Line Shell Prompt (`>`)
* **❌ Problem:** Installing the flagship bundle failed on `error: target not found: steghide`, and pasting a multi-line `for` loop left the terminal stuck on a `>` continuation prompt.
* **🔍 Root Cause:** `steghide` lives in the AUR (`yay -S steghide`) rather than BlackArch, and multi-line loops can break if pasted mid-line.
* **✅ Solution:** Removed `steghide` from the `pacman` list, pressed `Ctrl + C` to exit `>`, and ran the 6-category loop on a single clean line—bringing the system to **1,249 installed packages** with a clean unified kernel image build (`arch-linux.efi`).

---

### 🔟 German Keyboard (`QWERTZ`) Repeatedly Reverting to English (`US`)
* **❌ Problem:** Even after running `sudo localectl set-x11-keymap de` and `setxkbmap de`, XFCE kept resetting the keyboard layout back to English QWERTY after updates and reboots.
* **🔍 Root Cause:** XFCE's internal `keyboard-layout` daemon (`xfconf`) overrides system X11 defaults when a desktop session loads or refreshes.
* **✅ Solution:** Locked German (`de`) across **three layers** simultaneously (`localectl`, `xfconf-query`, and an XFCE `~/.config/autostart` desktop entry):
  ```bash
  sudo localectl set-x11-keymap de
  sudo localectl set-keymap de-latin1
  xfconf-query -c keyboard-layout -p /Default/XkbDisable -n -t bool -s false
  xfconf-query -c keyboard-layout -p /Default/XkbLayout -n -t string -s "de"
  xfconf-query -c keyboard-layout -p /Default/XkbVariant -n -t string -s ""
  mkdir -p ~/.config/autostart
  printf '[Desktop Entry]\nType=Application\nName=German Keyboard\nExec=setxkbmap de\nOnlyShowIn=XFCE;\n' > ~/.config/autostart/german-keyboard.desktop
  setxkbmap de
  ```

---

### 1️⃣1️⃣ Missing BlackArch Menu Entries & XFCE Panel Shortcuts
* **❌ Problem:** Installed security tools didn't appear in the XFCE Applications Menu, and right-clicking apps had no *"Add to Panel"* option.
* **🔍 Root Cause:** CLI tools lack `.desktop` GUI files, GUI BlackArch tools require `blackarch-menus` to populate menu categories, and XFCE panels use **Launcher** items instead of right-click menu pinning.
* **✅ Solution:** Installed `blackarch-menus`, reloaded `xfdesktop`, and added custom **Launcher** items via *Panel → Add New Items... → Launcher*.

---

## 🎯 Final Complete Post-Install Solution Script

> **💡 Note:** Run this script step-by-step as your regular `sudo`-enabled user (`blackcat`).

```bash
#!/usr/bin/env bash
# ==============================================================================
# 🐧 Complete Arch Linux Post-Install & Lightweight Workstation Setup
# ==============================================================================

# 1. Verify /boot is mounted & /etc/fstab is populated (adjust sda1 if needed)
lsblk -f
cat /etc/fstab
# If /boot is unmounted:
# sudo mount /dev/sda1 /boot
# sudo pacman -S --needed arch-install-scripts
# genfstab -U / | sudo tee /etc/fstab
# sudo mkinitcpio -P && sudo grub-mkconfig -o /boot/grub/grub.cfg

# 2. Full system update & essential base packages
sudo pacman -Syu --needed git base-devel ufw noto-fonts noto-fonts-emoji ttf-dejavu unzip p7zip man-db

# 3. Enable Firewall & NetworkManager
sudo ufw enable
sudo systemctl enable --now ufw
sudo systemctl enable --now NetworkManager

# 4. Intel Bay Trail Graphics, Audio & Lightweight XFCE Desktop
sudo pacman -S --needed mesa libva-intel-driver pipewire pipewire-pulse wireplumber
sudo pacman -S --needed xorg-server xfce4 xfce4-goodies network-manager-applet

# 5. Install yay-bin (AUR Helper) safely in user home directory
cd ~
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin && makepkg -si && cd ~ && rm -rf yay-bin

# 6. HDD Health Monitoring & Automatic Package Cache Cleanup
sudo pacman -S --needed smartmontools pacman-contrib
sudo systemctl enable --now paccache.timer

# 7. Essential CLI & System Admin Utilities
sudo pacman -S --needed htop btop fastfetch curl wget tmux rsync tree man-pages bash-completion net-tools bind lsof ncdu

# 8. Add BlackArch Repository (RWTH Aachen Mirror) & Sync Database
if ! grep -q "\[blackarch\]" /etc/pacman.conf; then
  printf '\n[blackarch]\nSigLevel = Never\nServer = https://ftp.halifax.rwth-aachen.de/blackarch/$repo/os/$arch\n' | sudo tee -a /etc/pacman.conf
fi
sudo pacman -Syu

# 9. Install Flagship Security Tools & Top 60 Curated Tools Across 6 Categories
sudo pacman -S --needed --noconfirm nmap wireshark-qt aircrack-ng hydra john sqlmap gobuster netcat whois tcpdump nikto metasploit burpsuite zaproxy responder impacket enum4linux-ng netexec ghidra radare2 binwalk gdb hashcat theharvester sherlock recon-ng exiftool foremost sleuthkit volatility3 kismet wifite bettercap ffuf feroxbuster wpscan whatweb masscan rustscan amass subfinder nuclei httpx dnsenum fierce dirb cewl crunch medusa ncrack socat proxychains-ng tor macchanger bully reaver pixiewps testdisk seclists blackarch-menus

for cat in blackarch-recon blackarch-scanner blackarch-webapp blackarch-wireless blackarch-forensic blackarch-cracker; do
  echo "=== Installing top 60 tools from $cat ==="
  sudo pacman -S --needed --noconfirm $(pacman -Sqg "$cat" | head -n 60)
done

# Optional AUR tools (e.g., steghide) & Wireshark non-root capture permissions
yay -S --needed --noconfirm steghide
sudo usermod -aG wireshark "$USER"

# 10. Lock German (QWERTZ) Keyboard Layout Permanently Across X11 & XFCE
sudo localectl set-x11-keymap de
sudo localectl set-keymap de-latin1
xfconf-query -c keyboard-layout -p /Default/XkbDisable -n -t bool -s false
xfconf-query -c keyboard-layout -p /Default/XkbLayout -n -t string -s "de"
xfconf-query -c keyboard-layout -p /Default/XkbVariant -n -t string -s ""
mkdir -p ~/.config/autostart
printf '[Desktop Entry]\nType=Application\nName=German Keyboard\nExec=setxkbmap de\nOnlyShowIn=XFCE;\n' > ~/.config/autostart/german-keyboard.desktop
setxkbmap de
xfdesktop --reload

echo "✅ Setup complete ($(pacman -Q | wc -l) packages installed)! Reboot and select 'Xfce Session'."
```

---

<div align="right">

### ✍️ *Crafted, Tested & Debugged on Arch Linux*
<sub>*Light • Fast • Built From Scratch by **blackcat*** 🐾</sub>

</div>
