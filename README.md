# 🐧 Corsair iCUE on Linux – Practical Alternatives

> Control your Corsair RGB, fans, pumps & more on Linux – *without* official iCUE.  

This document explains how you can get **iCUE-like functionality on Linux** using open-source tools:

- 🌈 **[OpenLinkHub](https://github.com/jurkovic-nikola/OpenLinkHub)** – Web UI for Corsair iCUE LINK Hub & other Corsair AIOs / hubs on Linux :contentReference[oaicite:0]{index=0}  
- 💧 **[liquidctl](https://github.com/liquidctl/liquidctl)** – Cross-platform CLI & Python drivers for AIO coolers and other devices (including many Corsair ones) :contentReference[oaicite:1]{index=1}  
- 🌐 **[openlinkhub.dev](https://openlinkhub.dev/)** – Official OpenLinkHub site

> ⚠️ **Disclaimer:** These projects are **community-driven**, not official Corsair software. Use at your own risk.

---

## 1️⃣ What you *can* and *can’t* do

### ✅ What *is* possible

With **OpenLinkHub** and **liquidctl**, you can:

- 🎨 Control **RGB lighting** on supported Corsair devices  
- 🌬 Manage **fan speeds**, **pump curves**, and **AIO coolers** :contentReference[oaicite:2]{index=2}  
- 🧠 Monitor **temperatures & system metrics**
- ⌨️ Manage some **keyboards, mice & headsets** via OpenLinkHub’s web dashboard :contentReference[oaicite:3]{index=3}  
- 🖥 Run a **web UI** on `http://localhost:27003` for easy control (OpenLinkHub) :contentReference[oaicite:4]{index=4}  
- 🧾 Script advanced setups via the `liquidctl` CLI + Python API :contentReference[oaicite:5]{index=5}  

### ❌ What is *not* available

- No native **Corsair iCUE** app for Linux  
- No guarantee that *every* Corsair device is supported  
- Some features may be missing or experimental (e.g. very new hardware, complex effects)

---

## 2️⃣ Key Projects

### 🌈 OpenLinkHub – Web Interface for Corsair Devices

**Repo:** https://github.com/jurkovic-nikola/OpenLinkHub  
**Website:** https://openlinkhub.dev/  

OpenLinkHub is an open-source **Linux interface for the iCUE LINK Hub and other Corsair AIOs / hubs**. It lets you: :contentReference[oaicite:6]{index=6}  

- 🖥 Control devices through a **web dashboard** (`http://localhost:27003`)  
- 🎛 Configure **AIO coolers, fans, pumps and LCDs**  
- 🎨 Edit RGB **lighting effects and profiles**  
- 🧠 View **system metrics**  
- 🎹 Support for **keyboards, mice, headsets, DDR4/DDR5 RAM** (where supported)

---

### 💧 liquidctl – CLI Drivers for Coolers & RGB

**Repo:** https://github.com/liquidctl/liquidctl  

`liquidctl` provides **command-line** and **Python** drivers for many AIO coolers and RGB / fan controllers, including several Corsair devices. :contentReference[oaicite:7]{index=7}  

Highlights:

- 🧰 Cross-platform (**Linux, Windows, macOS**)  
- ⚙️ `liquidctl list`, `liquidctl status`, `liquidctl set …` for direct control  
- 🐍 Python API for advanced automation  
- 🔁 Easy integration with **systemd** for automatic configuration at boot

---

## 3️⃣ Typical Setup Flow

### Step 1: Install OpenLinkHub 🧩

Check the latest installation methods in the README:  
👉 https://github.com/jurkovic-nikola/OpenLinkHub  

Common options (as of now): :contentReference[oaicite:8]{index=8}  

- **Debian/Ubuntu (PPA):**
  ```bash
  sudo add-apt-repository ppa:jurkovic-nikola/openlinkhub
  sudo apt update
  sudo apt install openlinkhub
- **Fedora/RHEL (Copr):**
  ```bash
  sudo dnf copr enable jurkovic-nikola/OpenLinkHub
  sudo dnf install OpenLinkHub
- **Manual build:**
  ```bash
  sudo apt-get install libudev-dev usbutils   # or distro equivalents
  git clone https://github.com/jurkovic-nikola/OpenLinkHub.git
  cd OpenLinkHub
  go build .
  chmod +x install.sh
  sudo ./install.sh