# MeshStation (English)

![Platform](https://img.shields.io/badge/platform-linux%20%7C%20macOS%20%7C%20windows-blue)
![Arch](https://img.shields.io/badge/arch-x86__64%20%7C%20ARM64-success)
![Install](https://img.shields.io/badge/install-portable-orange)
![License](https://img.shields.io/badge/license-GPL--3.0-lightgrey)

## Welcome

MeshStation is a Meshtastic SDR Analyzer & Desktop GUI. It passively listens to the RF spectrum, decodes live Meshtastic traffic directly from the air (no Meshtastic node required), and visualizes the mesh in real time.

> **Recommended:** use the **portable binaries** from the GitHub Releases page. No compilation needed.

---

## Quick Start (Portable)

1) Download the correct archive for your OS / CPU  
2) Extract the archive **into a folder** (keep all files together)  
3) Run the MeshStation executable

✅ **Fully portable**: no installer, no system-wide dependencies  
✅ The SDR runtime engine (GNU Radio-based) is **already included and optimized** in releases

---

## Latest Release Downloads.

These links always point to the **latest** stable release.

### Linux
- **ARM64 (aarch64)**  
  https://github.com/IronGiu/MeshStation/releases/latest/download/MeshStation_1.0.0_linux_aarch64.tar.gz
- **x86_64**  
  https://github.com/IronGiu/MeshStation/releases/latest/download/MeshStation_1.0.0_linux_x86_64.tar.gz

### macOS
- **Apple Silicon (arm64)**  
  https://github.com/IronGiu/MeshStation/releases/latest/download/MeshStation_1.0.0_macos_arm64.tar.gz
- **Intel (x86_64)**  
  https://github.com/IronGiu/MeshStation/releases/latest/download/MeshStation_1.0.0_macos_x86_64.tar.gz

### Windows
- **x86_64**  
  https://github.com/IronGiu/MeshStation/releases/latest/download/MeshStation_1.0.0_win_x86_64.zip

---

## Usage Notes

- Extract the archive **completely** before launching (don’t run from inside the compressed file).
- Keep the executable and the bundled engine/runtime in the **same folder structure**.
- If you move the folder, the app will still work (portable).

---

## RTL-SDR Drivers Setup Linux

### 1. Quick Installation (Recommended Method)

On most Linux distributions (Ubuntu, Debian, Linux Mint, Raspberry Pi
OS), open a terminal and run:

``` bash
sudo apt update && sudo apt install rtl-sdr
```

This installs the RTL-SDR utilities required to interact with the
device.

------------------------------------------------------------------------

### 2. Device Test

Plug in the RTL-SDR dongle and verify that the system detects it
correctly:

``` bash
rtl_test
```

Possible results:

**Success**

    Found 1 device(s)

Messages showing the detected tuner and chip appear. The device is ready
to use.

**Error: "Kernel driver is active"**\
The system loaded DVB-TV drivers instead of SDR drivers. Continue with
step 3.

**Error: "Permission denied"**\
Your user does not have permission to access the USB device. Continue
with step 4.

------------------------------------------------------------------------

### 3. Blacklist DVB-TV Drivers (If Needed)

Some systems automatically load drivers for digital TV receivers which
prevents SDR access.

Create the blacklist file:

``` bash
sudo nano /etc/modprobe.d/blacklist-rtl.conf
```

Add:

    blacklist dvb_usb_rtl28xxu

Save (`Ctrl+O`) and exit (`Ctrl+X`), then reboot the system.

------------------------------------------------------------------------

### 4. Udev Rules (Non-Root Permissions)

If you encounter permission errors, add udev rules so normal users can
access the device:

``` bash
sudo wget -O /etc/udev/rules.d/20-rtlsdr.rules https://raw.githubusercontent.com/rtlsdrblog/rtl-sdr-blog/master/rtl-sdr.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Reconnect the device or reboot to apply the changes.


## Developer Notes (Source / Environment)

### Clone the repository
```bash
git clone https://github.com/IronGiu/MeshStation.git
cd MeshStation
```

### Building
Compilation is **not required** for normal users.

The internal release build script (`build.py`) is **private** and used only to generate official portable binaries.

### Engine / runtime setup (GNU Radio)
If you want to recreate the runtime locally (for development, research, or packaging), see the OS-specific instructions inside the repository:

- `engine/` (Linux / macOS / Windows how-to)

> Note: in each folder of the specific os there is a script that automatically generates and optimizes the gnuradio runtime environment, it was not loaded ready due to the size and quantity of files it contains.

---