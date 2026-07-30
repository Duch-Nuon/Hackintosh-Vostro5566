# Hackintosh Setup — Dell Vostro 5566

> **Hardware:** Intel Core i5 7th Gen (Kaby Lake) · 16 GB RAM · 256 GB SSD · Intel HD 620
>
> **Platform:** Same as Dell Inspiron 15 5566/5567 — well-supported for Hackintosh.

---

## Folders (3 things to remember)

```
Hackintosh-Vostro5566/
├── build/          # tools & scripts — work here on Ubuntu
├── EFI/            # your boot folder — copy THIS to USB / SSD
├── backup/         # BIOS notes before you change anything
└── README.md
```

| Folder | What goes here |
|--------|----------------|
| **`build/`** | Clone OpCore-Simplify, linux-hardware-sniffer, ProperTree here. Generated `Report.json` lives here too. |
| **`EFI/`** | Final OpenCore folder. After OpCore-Simplify finishes, copy its output here. This is what you put on the USB stick. |
| **`backup/`** | `bios-settings.txt` — write down BIOS values before changing them. |

Create the folders:

```bash
mkdir -p ~/Hackintosh-Vostro5566/{build,EFI,backup}
```

---

## What to download

Clone everything into `build/`:

```bash
cd ~/Hackintosh-Vostro5566/build

git clone https://github.com/lzhoang2801/OpCore-Simplify.git
git clone https://github.com/jnzlab/linux-hardware-sniffer.git
git clone https://github.com/corpnewt/ProperTree.git
git clone https://github.com/corpnewt/GenSMBIOS.git   # optional — only if iCloud login fails later
```

| Tool | Purpose |
|------|---------|
| [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify) | Builds your EFI automatically |
| [linux-hardware-sniffer](https://github.com/jnzlab/linux-hardware-sniffer) | Creates `Report.json` on Ubuntu |
| [ProperTree](https://github.com/corpnewt/ProperTree) | Review `config.plist` before booting |
| [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) | Regenerate serial if iCloud won't sign in |

> **Have Windows?** Use [Hardware Sniffer](https://github.com/lzhoang2801/Hardware-Sniffer/releases) instead of linux-hardware-sniffer — copy the resulting `Report.json` + `ACPI/` folder into `build/`.

Similar laptops for reference only (do not copy their EFI): [Inspiron 5567](https://github.com/AmrMohamad/Hackintosh_Dell_Inspiron_15_5567) · [Vostro 3568](https://github.com/abbasabidii/hackintosh-Dell-Vostro-3568-macOS-EFI-OpenCore)

---

## Hardware Compatibility

| Component | Expected | Hackintosh Notes |
|-----------|----------|------------------|
| CPU | i5 7th Gen (Kaby Lake) | Good support; use `MacBookPro14,1` SMBIOS |
| GPU | Intel HD 620 | Works with WhateverGreen |
| RAM | 16 GB | Plenty for macOS |
| SSD | 256 GB | Fine; leave ~50 GB free after install |
| Audio | Realtek ALC3246 | Try layout-id `56` or `11`; may need ComboJack |
| WiFi | **Check yours first!** | Intel AC 3165 → itlwm/HeliPort. Qualcomm → replace card or USB WiFi |
| Ethernet | Realtek | Usually works out of the box |
| Trackpad | Synaptics/I2C | VoodooI2C kexts |
| Fingerprint | Likely present | Won't work — disable in BIOS if possible |

### Check your WiFi card (run on Linux)

```bash
lspci -nn | grep -i network
```

- **Intel 3165 / 3160** → Good, use itlwm kext
- **Qualcomm QCA9565 / QCA9377** → Replace M.2 card (~$15–25 for Intel 9260/AX200) or use USB WiFi

---

## BIOS Settings

Save these in `backup/bios-settings.txt` before making changes:

| Setting | Value |
|---------|-------|
| SATA Operation | **AHCI** |
| Secure Boot | **Disabled** |
| Legacy/CSM | **Disabled** (UEFI only) |
| VT-d | **Disabled** (or enable + `DisableIoMapper` in config) |
| CFG Lock | **Disabled** if available (may need modded BIOS) |
| Fast Boot | **Disabled** |
| USB Boot | **Enabled** |

---

## Recommended macOS Version

| Version | Notes |
|---------|-------|
| **Ventura 13** | Well supported — recommended starting point |
| **Sonoma 14** | Well supported |
| **Sequoia 15** | Possible but more tuning; 16 GB RAM is minimum |

Start with **Ventura** or **Sonoma** for the smoothest experience.

---

## Setup — 6 steps

### 1. Prepare

```bash
mkdir -p ~/Hackintosh-Vostro5566/{build,EFI,backup}
lspci -nn | grep -i network    # check WiFi card
```

Clone the tools (see [What to download](#what-to-download)). Note BIOS settings in `backup/bios-settings.txt`.

### 2. Hardware report

```bash
sudo apt install python3 python3-pip python3-venv git pciutils usbutils
cd ~/Hackintosh-Vostro5566/build/linux-hardware-sniffer
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python3 Hardware-Sniffer-CLI.py -e -o SysReport
```

You get `SysReport/Report.json` + `SysReport/ACPI/`. Do **not** use `lshw -json`.

### 3. Build EFI

```bash
cd ~/Hackintosh-Vostro5566/build/OpCore-Simplify
python3 OpCore-Simplify.py
```

- Load `Report.json` and the `ACPI/` folder
- Pick **Ventura 13** or **Sonoma 14**
- Audio layout: **56** or **11** (ALC3246)
- Click **Build OpenCore EFI**

### 4. Copy to `EFI/` and check

```bash
cp -r ~/Hackintosh-Vostro5566/build/OpCore-Simplify/Results/EFI/* ~/Hackintosh-Vostro5566/EFI/
```

- [ ] Review `EFI/OC/config.plist` in ProperTree
- [ ] Check serial at https://checkcoverage.apple.com/
- [ ] Validate at https://opencore.slowgeek.com/

> **If OpCore fails or won't boot:** build manually with the [Dortania Kaby Lake guide](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/kaby-lake.html).

### 5. USB + install

- [ ] 16 GB+ USB drive with macOS installer
- [ ] Copy `EFI/` folder to the USB's EFI partition
- [ ] Set BIOS (AHCI, Secure Boot off, UEFI only — see table above)
- [ ] Boot USB → install macOS → copy `EFI/` to SSD → reboot

### 6. After install

- [ ] Map USB ports ([guide](https://dortania.github.io/OpenCore-Post-Install/usb/intel-mapping.html))
- [ ] HeliPort app (Intel WiFi) · ComboJack (headphone jack)
- [ ] Test sleep, audio, trackpad, brightness
- [ ] Sign into iCloud (after serial check)

---

## Key Guides

- [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify) — recommended EFI generator
- [linux-hardware-sniffer](https://github.com/jnzlab/linux-hardware-sniffer) — hardware report on Ubuntu
- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) — manual fallback & troubleshooting reference
- [Kaby Lake Laptop config.plist](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/kaby-lake.html)
- [Post-Install](https://dortania.github.io/OpenCore-Post-Install/)

---

## Important Warnings

1. **Back up** all data before partitioning — you will lose everything on the target drive.
2. **Never use another person's EFI/config as-is** — OpCore-Simplify generates your own SMBIOS, but always verify the serial before signing into iCloud.
3. **OpCore-Simplify is a starting point, not a guarantee** — review the generated EFI and expect laptop-specific tuning (trackpad, audio, USB map).
4. **256 GB SSD** is tight for dual-boot — consider a larger drive or external storage.
5. **Dual-boot with Windows:** leave space unpartitioned or create APFS during macOS install; keep Windows EFI entries.
6. **Fingerprint reader** will not work on macOS — disable in BIOS if possible.
7. **Qualcomm WiFi** does not work natively — budget for an Intel M.2 card swap.

---

## My Hardware Notes

> Fill these in when you check your laptop:

- WiFi card model: _______________
- Current OS: _______________
- BIOS version: _______________
- Target macOS version: _______________
- Dual-boot plan (yes/no): _______________

---

## Troubleshooting Quick Reference

| Problem | Likely Fix |
|---------|------------|
| Stuck at Apple logo | Verbose boot (`-v`), check kexts and config.plist |
| No WiFi | Check card model; install itlwm + HeliPort, or swap card |
| No audio | Try different layout-ids (56, 11, 28); install ComboJack |
| No trackpad | Add VoodooI2C + VoodooI2CHID kexts |
| Sleep/wake issues | Add/fix SSDT-GPRW, check `_PR.Wak` patches |
| iCloud won't sign in | Regenerate unique SMBIOS with GenSMBIOS |
| Boot loop after install | Copy EFI to SSD EFI partition; reset NVRAM |
