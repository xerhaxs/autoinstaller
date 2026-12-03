# Ubuntu Desktop 24.04 LTS – Autoinstall

This repository contains an `autoinstall.yaml` for an automated, unattended
installation of Ubuntu Desktop 24.04 LTS. It was created for a programming
workshop and sets up a ready-to-use development environment.

---

## What gets installed

| Category | Software |
|---|---|
| **IDE & Editors** | Visual Studio Code, Arduino IDE |
| **Programming** | Python 3, pip, venv, build-essential, Java 17 |
| **Python Libraries** | Adafruit CircuitPython DHT (system-wide, `--break-system-packages`) |
| **Hardware Tools** | i2c-tools, libgpiod2, libfuse2t64 (for AppImages) |
| **Office & Browser** | LibreOffice (DE), Firefox |
| **Multimedia** | VLC |
| **Utilities** | git, curl, wget, htop, vim, nano, net-tools |
| **Imaging** | Raspberry Pi Imager |

---

## Requirements

- A bootable USB stick with the **Ubuntu Desktop 24.04 LTS** ISO
- A second USB stick containing the `autoinstall.yaml`
- An active internet connection via ethernet cable (DHCP)
- Target machine with an internal SSD

---

## Usage

### 1. Prepare the USB sticks

- Create a bootable USB stick with the **Ubuntu Desktop 24.04 LTS** ISO
  using a tool like **Rufus** or **Balena Etcher**.
- Copy the `autoinstall.yaml` to the root directory of a second USB stick.

### 2. Boot from the Ubuntu Live ISO

- Connect both USB sticks to the target machine.
- Boot the target machine from the Ubuntu Desktop 24.04 LTS USB stick.
- Wait for the Live desktop to load.

### 3. Launch the installer

- Click on **Install Ubuntu** on the Live desktop to open the GUI installer.

### 4. Select the autoinstall.yaml

The installer does not offer a file chooser – it expects the **location** of the
file as a URL. A local `file://` path works.

- In the Live session, open **Files** and click on the second USB stick once so
  that it gets mounted. It appears under `/media/ubuntu/<LABEL>/`
  (`<LABEL>` is the name of the stick, e.g. `/media/ubuntu/AUTOINSTALL/`).
- In the installer, choose **Automated installation** when asked for the
  type of installation.
- Enter the path to the file, e.g.
  `file:///media/ubuntu/AUTOINSTALL/autoinstall.yaml`

> 💡 Alternative without a second stick: If the boot stick was created with
> **Rufus** (ISO mode, writable FAT32 partition), copy `autoinstall.yaml` to the
> root directory of the boot stick. The installer then finds the file on its own.
> This does not work with Balena Etcher, which creates a read-only stick.

### 5. Wait for the installation to complete

- The installation will run fully automated based on the `autoinstall.yaml`.
- All software packages and Snaps will be
  downloaded and installed automatically during the process.
- Once finished, the system will reboot automatically.

---

## Notes

> ⚠️ **The largest disk (the internal SSD) will be wiped and formatted without any prompt.**
> Only the target SSD and the two USB sticks (each smaller than the SSD) may be
> connected during installation to avoid accidental data loss.

> ℹ️ The user `azubi` is added to the groups `sudo`, `adm` and `dialout`.
> `dialout` is required to upload sketches to an Arduino via USB.

> ⚠️ **An active internet connection via ethernet cable is required** during
> installation, as software packages and Snaps are downloaded during the
> installation process.
