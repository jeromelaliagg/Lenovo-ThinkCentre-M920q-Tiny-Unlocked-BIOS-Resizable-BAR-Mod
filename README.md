# Lenovo ThinkCentre M920q Tiny - Unlocked BIOS & Resizable BAR Mod

A modified BIOS dump for the **Lenovo ThinkCentre M920q Tiny** that unlocks all hidden BIOS menus and enables **Resizable BAR (ReBAR)** support—ideal for maximizing performance with discrete low-profile GPUs like the AMD Radeon RX 6400.

![Lenovo ThinkCentre M920 Tiny RX6400](Lenovo%20ThinkCentre%20M920%20Tiny%20RX6400.jpg)

> ⚠️ **DISCLAIMER & WARNING:**
>
> Flashing a modified BIOS carries inherent risks and can brick your motherboard if done improperly. **Always make a full backup of your original BIOS chips (`JBIOS1` and `JBIOS2`) before writing anything.** Proceed at your own risk.

## 🛠️ Hardware & Software Requirements

* **Hardware Programmer:** CH341A USB Programmer (with 3.3V mod recommended) + SOIC8 Test Clip (or desoldering equipment)
* **Flashing Software:** NeoProgrammer

## 💾 BIOS Chip Mapping & Files

The M920q motherboard utilizes a dual-BIOS chip setup. Ensure you flash the correct binary file to its corresponding physical chip on the board:

| Motherboard Label | IC Chip Model | Binary File to Flash | Board Location Reference |
| :--- | :--- | :--- | :--- |
| **JBIOS1** | Winbond `25Q128JVSQ` (16MB) | `25Q128JVSQ.bin` | ![JBIOS1 25Q128JVSQ](JBIOS1%2025Q128JVSQ.jpg) |
| **JBIOS2** | Winbond `25Q64JVSIQ` (8MB) | `25Q64JVSIQ.bin` | ![JBIOS2 25Q64JVSIQ](JBIOS2%2025Q64JVSIQ.jpg) |

## ⚡ Flashing Instructions (NeoProgrammer + CH341A)

1. **Disconnect Power:** Unplug the AC adapter and remove the CMOS battery from the M920q motherboard.
2. **Backup Original Chips (Crucial):**
   * Connect the CH341A clip to **JBIOS1** (`25Q128JVSQ`).
   * Open **NeoProgrammer**, click **Detect**, select the chip, click **Read IC**, and save a backup copy of your original dump.
   * Repeat the exact same backup process for **JBIOS2** (`25Q64JVSIQ`).
3. **Flash Modified BIOS:**
   * With **JBIOS1** connected, open `25Q128JVSQ.bin` in NeoProgrammer.
   * Click **Erase IC** $\rightarrow$ **Blank Check** $\rightarrow$ **Write IC** $\rightarrow$ **Verify IC**.
   * Move the clip to **JBIOS2**, open `25Q64JVSIQ.bin`, and repeat: **Erase IC** $\rightarrow$ **Blank Check** $\rightarrow$ **Write IC** $\rightarrow$ **Verify IC**.
4. **First Boot:**
   * Reinstall the CMOS battery and reconnect power.
   * *Note: The first boot may take longer than usual and power-cycle a couple of times while the system initializes the new ME/BIOS regions.*

## ✅ Resizable BAR Verification

After enabling **Above 4G Decoding** and **Re-Size BAR Support** in the unlocked BIOS, you can verify that Resizable BAR is active in Windows using GPU-Z or `ReBarState`:

![Resizable BAR State](ReBarState.png)

## 📸 Unlocked BIOS Menu Preview

Below are screenshots showcasing the unlocked menus and Resizable BAR configuration options available after flashing:

### Main & Devices Menus

| Main Menu | Devices Menu |
| :---: | :---: |
| ![00 BIOS - MAIN](00%20BIOS%20-%20MAIN.jpg) | ![01 BIOS - DEVICES](01%20BIOS%20-%20DEVICES.jpg) |

### Chipset & Resizable BAR Configuration

| Chipset Menu | System Agent (SA) Configuration |
| :---: | :---: |
| ![02 BIOS - DEVICES - CHIPSET](02%20BIOS%20-%20DEVICES%20-%20CHIPSET.jpg) | ![03 BIOS - DEVICES - CHIPSET - SA CONF](03%20BIOS%20-%20DEVICES%20-%20CHIPSET%20-%20SA%20CONF.jpg) |

| PCH-IO Configuration |
| :---: |
| ![04 BIOS - DEVICES - CHIPSET - PCH-IO CONF](04%20BIOS%20-%20DEVICES%20-%20CHIPSET%20-%20PCH-IO%20CONF.jpg) |

### Advanced Menus

| Advanced Menu | Advanced Sub-Menu |
| :---: | :---: |
| ![05 BIOS - ADVANCED](05%20BIOS%20-%20ADVANCED.jpg) | ![06 BIOS - ADVANCED - ADVANCED](06%20BIOS%20-%20ADVANCED%20-%20ADVANCED.jpg) |
