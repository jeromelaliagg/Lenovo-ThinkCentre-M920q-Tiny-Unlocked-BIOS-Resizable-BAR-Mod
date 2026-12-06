# Lenovo ThinkCentre M920q Tiny - Unlocked BIOS & Resizable BAR Mod

A modified BIOS dump for the **Lenovo ThinkCentre M920q Tiny** that unlocks all hidden BIOS menus and enables **Resizable BAR (ReBAR)** support, ideal for getting the most out of low-profile discrete GPUs such as the **AMD Radeon RX 6400**. The repository also ships an **AMD Software tuning unlock** for the RX 6400 (registry + preset profile).

[![Lenovo ThinkCentre M920 Tiny RX6400](Lenovo%20ThinkCentre%20M920%20Tiny%20RX6400.jpg)](Lenovo%20ThinkCentre%20M920%20Tiny%20RX6400.jpg)

> ⚠️ **DISCLAIMER & WARNING**
>
> Flashing a modified BIOS can brick your motherboard if done improperly. **Always back up both original BIOS chips (`JBIOS1` and `JBIOS2`) before writing anything.** Editing the registry and overclocking/undervolting a GPU can also cause crashes or hardware damage. Everything here is provided as-is, **use at your own risk**.

---

## 📑 Table of Contents

1. [Repository Contents](#-repository-contents)
2. [Hardware & Software Requirements](#️-hardware--software-requirements)
3. [BIOS Chip Mapping & Files](#-bios-chip-mapping--files)
4. [Flashing Instructions](#-flashing-instructions-neoprogrammer--ch341a)
5. [Resizable BAR Verification](#-resizable-bar-verification)
6. [RX 6400 - AMD Software (Tuning Unlock)](#-rx-6400---amd-software-tuning-unlock)
7. [Unlocked BIOS Menu Preview](#-unlocked-bios-menu-preview)

---

## 📂 Repository Contents

| Path | Description |
| --- | --- |
| `25Q128JVSQ.bin` | Modified BIOS image for chip **JBIOS1** (16 MB) |
| `25Q64JVSIQ.bin` | Modified BIOS image for chip **JBIOS2** (8 MB) |
| `JBIOS1 25Q128JVSQ.jpg`, `JBIOS2 25Q64JVSIQ.jpg` | Photos showing where each chip sits on the board |
| `00`-`06 BIOS - *.jpg` | Screenshots of the unlocked BIOS menus |
| `ReBarState.png` | Screenshot proving Resizable BAR is active |
| `RX6400 - AMD Software/01 registry.reg` | Registry file that unlocks tuning on the RX 6400 |
| `RX6400 - AMD Software/02 config.xml` | AMD Software tuning profile with pre-settings |

---

## 🛠️ Hardware & Software Requirements

- **Hardware programmer:** CH341A USB programmer (3.3 V mod recommended) + SOIC8 test clip (or desoldering equipment)
- **Flashing software:** NeoProgrammer

---

## 💾 BIOS Chip Mapping & Files

The M920q motherboard uses a dual-BIOS-chip setup. Flash each binary to its matching physical chip:

| Motherboard Label | IC Chip Model | Binary File to Flash | Board Location |
| --- | --- | --- | --- |
| **JBIOS1** | Winbond `25Q128JVSQ` (16 MB) | `25Q128JVSQ.bin` | [![JBIOS1](JBIOS1%2025Q128JVSQ.jpg)](JBIOS1%2025Q128JVSQ.jpg) |
| **JBIOS2** | Winbond `25Q64JVSIQ` (8 MB) | `25Q64JVSIQ.bin` | [![JBIOS2](JBIOS2%2025Q64JVSIQ.jpg)](JBIOS2%2025Q64JVSIQ.jpg) |

---

## ⚡ Flashing Instructions (NeoProgrammer + CH341A)

1. **Disconnect power:** Unplug the AC adapter and remove the CMOS battery from the M920q motherboard.
2. **Back up the original chips (crucial):**
   - Connect the CH341A clip to **JBIOS1** (`25Q128JVSQ`).
   - Open **NeoProgrammer**, click **Detect**, select the chip, click **Read IC**, and save a copy of the original dump.
   - Repeat the same backup for **JBIOS2** (`25Q64JVSIQ`).
3. **Flash the modified BIOS:**
   - With **JBIOS1** connected, open `25Q128JVSQ.bin` in NeoProgrammer.
   - Click **Erase IC** → **Blank Check** → **Write IC** → **Verify IC**.
   - Move the clip to **JBIOS2**, open `25Q64JVSIQ.bin`, and repeat: **Erase IC** → **Blank Check** → **Write IC** → **Verify IC**.
4. **First boot:**
   - Reinstall the CMOS battery and reconnect power.
   - *The first boot may take longer than usual and power-cycle a couple of times while the system initializes the new ME/BIOS regions.*

---

## ✅ Resizable BAR Verification

After enabling **Above 4G Decoding** and **Re-Size BAR Support** in the unlocked BIOS, verify that Resizable BAR is active in Windows using GPU-Z or `ReBarState`:

[![Resizable BAR State](ReBarState.png)](ReBarState.png)

---

## 🎮 RX 6400 - AMD Software (Tuning Unlock)

The folder [`RX6400 - AMD Software`](RX6400%20-%20AMD%20Software) contains two files. The RX 6400 ships with its tuning controls locked in AMD Software (Adrenalin). Apply them **in order**:

| Step | File | Purpose |
| --- | --- | --- |
| 1 | `01 registry.reg` | Unlocks the tuning options (clock, power, fan) for the RX 6400 |
| 2 | `02 config.xml` | Applies the pre-configured tuning settings |

### Requirements

- Radeon RX 6400 installed, with the latest **AMD Software: Adrenalin Edition** driver
- Administrator rights (needed to write to `HKEY_LOCAL_MACHINE`)

### How to use

1. **Back up the registry key** first: open `regedit`, go to the key shown below, right-click → **Export**.
2. **Check the adapter number** (see the note under [Key path](#key-path)). If your RX 6400 is not `0000`, edit the `.reg` file and change the number at the end of the key path.
3. Double-click **`01 registry.reg`** and confirm the prompts.
4. **Reboot** the PC.
5. Open **AMD Software → Performance → Tuning**, click the **Import** (up-arrow) icon and select **`02 config.xml`**, then click **Apply**.
6. Test for stability (games, benchmark, idle) before keeping the settings.

### To revert

- Open `regedit`, go to the key below and **delete the value `PP_PhmSoftPowerPlayTable`**, then reboot.
- In AMD Software, use **Reset** on the Tuning page (or a clean driver install with DDU).

---

### 🔍 What's inside `01 registry.reg`

The file is short in structure but contains one very large value. Here is what each part means:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\0000]
"PP_PhmSoftPowerPlayTable"=hex:82,0a,13,00,02,22,03,1c,0a,00,00,76,4a,00,00,84,\
  ...
```

| Part | Meaning |
| --- | --- |
| `Windows Registry Editor Version 5.00` | Standard header for a modern `.reg` file. The file itself is saved as UTF-16, which is normal for Windows. |
| `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class` | The registry location where Windows stores per-class **driver settings**. |
| `{4d36e968-e325-11ce-bfc1-08002be10318}` | The fixed GUID of the **"Display adapters"** device class. Every graphics card is registered under it. |
| `\0000` | The **instance number** of the adapter. Each GPU gets its own numbered subkey (`0000`, `0001`, …). |
| `"PP_PhmSoftPowerPlayTable"` | The value name. *PP* = PowerPlay, *Phm* = Power Hardware Manager, **SoftPowerPlay** = a software override of the card's PowerPlay table. |
| `=hex:` … | The data type is **REG_BINARY**: raw bytes written as comma-separated hex. The trailing `\` just continues the line. |

#### Key path

Every Windows PC numbers display adapters in the order it detected them. The M920q has an **Intel UHD 630 iGPU** as well as the RX 6400, so the RX 6400 may **not** be `0000`. To check:

1. Open `regedit` and browse to
   `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}`
2. Click each numbered subkey (`0000`, `0001`, …) and read the **`DriverDesc`** value.
3. Use the number whose `DriverDesc` says **AMD Radeon RX 6400**, and edit the `.reg` path to match before importing.

#### What the SoftPowerPlay table does

A Radeon card normally gets its clock, power and fan limits from the **PowerPlay table stored in its VBIOS**. When the AMD driver finds `PP_PhmSoftPowerPlayTable` in the registry, it uses that table **instead of** the VBIOS one. The table in this file raises or removes the restrictions the RX 6400 ships with, so the Manual Tuning controls in AMD Software become usable.

Some facts about the blob that can be verified directly from the file:

- It is **2,690 bytes** long, and its first two bytes (`82,0a` → `0x0A82` = 2690) are the table's own size field, so it is a complete, self-consistent table.
- Numbers are stored **little-endian**, 4 bytes at a time. For example `12,09,00,00` = `0x0912` = **2322**, which is a clock limit in MHz. The same 2322 figure shows up in `02 config.xml`.
- The remaining bytes hold the other limits (clocks, power, fan and feature flags). **The hex is not meant to be edited by hand**; one wrong byte can cause the driver to reject the table or the GPU to misbehave.

> ℹ️ An annotated copy of the file with `;` comment lines explaining all of the above is included as `01 registry (annotated).reg`. It imports exactly the same data as the original.

> ⚠️ This table was built for a specific RX 6400 (device ID `743F`, revision `C7`). Other board partners' cards can have different VBIOS limits. If your card differs, ask for the table to be regenerated rather than importing it blindly.

---

### 🔍 What's inside `02 config.xml`

This is a **profile exported from AMD Software** (Performance → Tuning → Export). It holds the pre-settings that get applied after the unlock.

| Element | Meaning |
| --- | --- |
| `<GPU DevID="743F" RevID="C7">` | The card this profile belongs to (Navi 24, Radeon RX 6400). AMD Software will not apply it to a different GPU. |
| `<PPW Value="1"/>` | Marks the profile as using the (soft) PowerPlay table, i.e. the one unlocked by the `.reg`. |
| `<FEATURE ID="…" Enabled="…">` | One tuning feature. AMD uses internal numeric IDs, and these are **not publicly documented**. |
| `<STATE ID="…" Enabled="…" Value="…"/>` | The individual settings and their values inside a feature. |

What can be read from this profile:

| Feature ID | What it appears to be | Values in this profile |
| --- | --- | --- |
| `3` | Power limit tuning (enabled) | `-10` and `0`: appears to be a **-10 %** power adjustment |
| `26` | GPU clock range | min **500** MHz / max **2322** MHz stored, but its states are set to `False` (not forced) |
| `22` | Fan curve (enabled) | Temperature/speed pairs: 45 °C → 0 %, 55 °C → 10 %, 70 °C → 40 %, 80 °C → 70 %, 90 °C → 100 % |
| `5` | Memory / related tuning | `2000` stored, state set to `False` |
| `100`, `101`, `102`, `12`, `8`, `17`-`21`, `27` | Other AMD features (e.g. memory timing, Fast Timing, zero-RPM style options) | Mostly disabled/default |

> ℹ️ The "appears to be" labels are best interpretations of AMD's undocumented IDs, based on the values. The reliable way to see exactly what the profile does is to **import it and look at the Tuning page** in AMD Software, where every changed slider is shown.

---

## 📸 Unlocked BIOS Menu Preview

Screenshots of the unlocked menus and Resizable BAR options after flashing:

### Main & Devices Menus

| Main Menu | Devices Menu |
| --- | --- |
| [![Main](00%20BIOS%20-%20MAIN.jpg)](00%20BIOS%20-%20MAIN.jpg) | [![Devices](01%20BIOS%20-%20DEVICES.jpg)](01%20BIOS%20-%20DEVICES.jpg) |

### Chipset & Resizable BAR Configuration

| Chipset Menu | System Agent (SA) Configuration |
| --- | --- |
| [![Chipset](02%20BIOS%20-%20DEVICES%20-%20CHIPSET.jpg)](02%20BIOS%20-%20DEVICES%20-%20CHIPSET.jpg) | [![SA Conf](03%20BIOS%20-%20DEVICES%20-%20CHIPSET%20-%20SA%20CONF.jpg)](03%20BIOS%20-%20DEVICES%20-%20CHIPSET%20-%20SA%20CONF.jpg) |

| PCH-IO Configuration |
| --- |
| [![PCH-IO Conf](04%20BIOS%20-%20DEVICES%20-%20CHIPSET%20-%20PCH-IO%20CONF.jpg)](04%20BIOS%20-%20DEVICES%20-%20CHIPSET%20-%20PCH-IO%20CONF.jpg) |

### Advanced Menus

| Advanced Menu | Advanced Sub-Menu |
| --- | --- |
| [![Advanced](05%20BIOS%20-%20ADVANCED.jpg)](05%20BIOS%20-%20ADVANCED.jpg) | [![Advanced Sub](06%20BIOS%20-%20ADVANCED%20-%20ADVANCED.jpg)](06%20BIOS%20-%20ADVANCED%20-%20ADVANCED.jpg) |
