# Pluto Nano / Pluto+ (AD9363) on TETRA (EA Station / BlueStation / FlowStation)

Complete, field-tested guide and firmware files to run **Pluto Nano / Pluto+ (Zynq Z7010 / AD9363)** as a **TETRA Base Station (BS)** on **Raspberry Pi 4** with **EA Station Multi**, **BlueStation**, or **FlowStation**.

> **Tested & verified by YO8TNC** (`438.025 MHz` DL / `433.025 MHz` UL, TetraPack / Brew) with **Motorola MTP3350** and **Motorola MXP600**.

---

## ⚠️ DISCLAIMER & IMPORTANT WARNING (READ FIRST!)
* **USE AT YOUR OWN RISK:** Flashing custom firmware onto your Pluto Nano / Pluto+ is performed **strictly at your own risk**. An interrupted flash, power loss, wrong board revision, or incompatible image **can permanently brick your Pluto SDR**.
* **ALWAYS BACK UP YOUR ORIGINAL FIRMWARE FIRST:** Before writing anything to the Pluto device, back up its stock flash partitions (`mtd0`–`mtd4`) from your Raspberry Pi to both your SD card and your PC so you can recover or restore the factory firmware if needed.
* **DO NOT FLASH FROM WINDOWS:** Perform the backup and firmware update directly from the **Raspberry Pi** over SSH, as Windows can write hidden system files (`System Volume Information`) onto the Pluto virtual drive and corrupt the QSPI flash process.

---

## Step 1: Back Up Stock Firmware & Flash `pluto.itb` via Raspberry Pi

Connect the Pluto Nano **`SLAVE`** micro-USB port to a **black USB 2.0 port** on the Raspberry Pi 4 (do **not** use the `UART` port, and avoid blue USB 3.0 ports).

### 1A. Back up the original Pluto firmware & SoapySDR driver
Run these commands in PuTTY / SSH on your Raspberry Pi:

```bash
# Create backup folders on the Raspberry Pi
mkdir -p ~/pluto-backup ~/driver-backup

# Back up the original SoapyPlutoSDR driver
cp /usr/local/lib/SoapySDR/modules0.8/libPlutoSDRSupport.so ~/driver-backup/ 2>/dev/null || true

# Back up all original QSPI flash partitions from Pluto Nano over SSH (default password: analog)
ssh root@192.168.2.1 "cat /dev/mtd0" > ~/pluto-backup/mtd0_boot.bin
ssh root@192.168.2.1 "cat /dev/mtd1" > ~/pluto-backup/mtd1_bootenv.bin
ssh root@192.168.2.1 "cat /dev/mtd2" > ~/pluto-backup/mtd2_config.bin
ssh root@192.168.2.1 "cat /dev/mtd3" > ~/pluto-backup/mtd3_firmware.itb
ssh root@192.168.2.1 "cat /dev/mtd4" > ~/pluto-backup/mtd4_spare.bin
ls -lh ~/pluto-backup/
```
*(Copy the `~/pluto-backup/` folder to your PC via WinSCP/SCP before continuing!)*

### 1B. Write the timestamp-enabled firmware (`pluto.itb`) from Raspberry Pi
1. Download the custom `pluto.itb` image (from this repository or the release link below):
   ```bash
   cd ~
   wget -O pluto.itb https://github.com/Yo8tnc/Pluto-Nano-TETRA-BS/raw/main/pluto.itb

   ```
2. Mount the Pluto virtual mass-storage partition (`/dev/sda1`) on the Raspberry Pi, copy `pluto.itb`, sync, and unmount cleanly:
   ```bash
   sudo mkdir -p /mnt/pluto
   sudo mount /dev/sda1 /mnt/pluto
   sudo cp ~/pluto.itb /mnt/pluto/pluto.itb
   sudo sync
   sudo umount /mnt/pluto
   ```
3. **DO NOT UNPLUG THE USB CABLE OR POWER OFF!**  
   Watch the LED on Pluto Nano: it will blink rapidly for **3–4 minutes** while writing `pluto.itb` into QSPI flash. Wait until the LED returns to its normal steady heartbeat blink, then reboot or reconnect it.

---

## Step 2: Build & Install `SoapyPlutoSDR-ts` on Raspberry Pi 4

Compile the `sdr_gadget_timestamping` branch of `pgreenland/SoapyPlutoSDR` so SoapySDR activates `Timestamps: YES` and `IP direct mode`:

```bash
# 1. Install build dependencies
sudo apt update && sudo apt install -y git cmake g++ libsoapysdr-dev libiio-dev libad9361-dev

# 2. Clone and build the timestamping branch
cd ~
git clone https://github.com/pgreenland/SoapyPlutoSDR.git -b sdr_gadget_timestamping SoapyPlutoSDR-ts
cd SoapyPlutoSDR-ts
mkdir build && cd build
cmake ..
make -j4
sudo make install
sudo ldconfig
```

### Verify Hardware Timestamping
Run the probe command to confirm `Timestamps: YES`:

```bash
SoapySDRUtil --probe="driver=plutosdr,uri=ip:192.168.2.1,direct=1,timestamp_every=1024" 2>&1 | grep -i -E "timestamp|direct|error|fail|INFO"
```

Expected output:
```text
Probe device driver=plutosdr,uri=ip:192.168.2.1,direct=1,timestamp_every=1024
[INFO] Opening URI ip:192.168.2.1...
[INFO] IP direct mode enabled!
[INFO] RX timestamping enabled, every 1024 samples
[INFO] TX timestamping enabled, every 1024 samples
  Timestamps: YES
```

---

## Step 3: Base Station Configuration

### Option A: EA Station Multi (Web Panel)
Open `http://<raspberry-ip>/#radio` and configure:
* **Mode:** `TETRA` *(single mode; simultaneous `TETRA + DMR` requires an SXceiver board)*
* **SoapySDR device:**
  ```text
  driver=plutosdr,uri=ip:192.168.2.1,direct=1,timestamp_every=1024
  ```
* **Sample rate:** `1000000` *(or `600000` for lower USB bandwidth)*
* **PPM correction:** `18.25` *(Pluto Nano's onboard 40 MHz crystal typically has a ~-18.2 ppm / ~8 kHz offset in UHF. Fine-tune with an SDR + TETRA Air Interface Analyzer until `Freq. error` is within ±20 Hz; without this, radios stay in **No Service**).*
* **tx_gain_PGA:** `35` *(gives a clean ~26 dB MER constellation with `0.0%` CRC errors without saturating nearby handheld receivers)*
* **rx_gain_PGA:** `20`

Click **Save and apply**.

### Option B: BlueStation / FlowStation (`bluestation.toml`)
For standalone **BlueStation** or **FlowStation** setups using `bluestation-bs`, configure `[phy_io]` in `bluestation.toml`:

```toml
stack_mode = "Bs"

[phy_io]
backend = "SoapySdr"

[phy_io.soapysdr]
tx_freq = 438025000
rx_freq = 433025000
ppm_err = 18.25
sample_rate = 1000000
device = "driver=plutosdr,uri=ip:192.168.2.1,direct=1,timestamp_every=1024"
rx_antenna = "A_BALANCED"
tx_antenna = "A"
```

Restart the service:
```bash
sudo systemctl restart bluestation-bs
```

---

## Step 4: Known Limitations & Cause of Occasional ~1-Second Dropouts

Even when properly calibrated (`Freq. error` near `0 Hz`, `MER ~26 dB`, `0.0%` CRC errors), **random, brief (~1 second) signal dropouts** can still occur (manifesting as a brief red LED / *Disconnected* flash on Motorola MTP3350, or slower registration and more frequent re-syncs on stricter newer radios like Motorola MXP600).

This is a **hardware limitation of Pluto Nano**, not a software bug:

1. **Disciplined Carrier vs. Undisciplined Baseband Symbol Clock (`~ -19 ppm`):**
   * Setting `ppm_err = 18.25` shifts the RF local oscillator so the carrier frequency (`438.025 MHz`) sits at `0 Hz` error, allowing radios to find and register on the cell.
   * However, it does **not** discipline the physical 40 MHz crystal driving the baseband symbol rate (`Symbol clock` remains around `-19 ppm`). Over time, TDMA timeslots drift relative to the handheld's internal clock until a frame slip occurs, forcing the radio to drop for ~1 second and re-synchronize. Newer terminals (e.g., Motorola MXP600) enforce tighter ETSI symbol-clock tolerances than older series (e.g., MTP3350).
   * **Hardware Fix:** Replace the onboard 40 MHz oscillator with a high-stability **0.5 ppm TCXO** or feed an external **10 MHz / 40 MHz GPSDO** reference to the board.
2. **USB-over-IP (RNDIS) Jitter (`ip:192.168.2.1`):**
   * Because Pluto Nano streams IQ samples over virtual Ethernet (`rndis_host` / `eth1`), occasional USB/network scheduling jitter on the Raspberry Pi can cause momentary IQ buffer underruns (briefly dropping MER from ~26 dB to ~16 dB).
   * **Mitigation:** Always use a **black USB 2.0 port** on the Raspberry Pi 4, use a short shielded micro-USB data cable on the `SLAVE` port, and disable **Energy Economy / Power Save** and **Background Cell Scan** in the handheld's CPS codeplug.
---

## Step 5: Auto-Recovery Watchdog for USB-IP Stream Lockups (Recommended)

After 2–3 hours of continuous operation, Pluto Nano's USB-over-IP (`ip:192.168.2.1`) RX stream may occasionally stall (`SoapySDR: recoverable RX Timeout` / `rxtx_timeslot failed (RxReadError)` repeating every 5 seconds), stopping RF transmission until the service is restarted.

Add this lightweight cron watchdog on your Raspberry Pi to automatically restart the base station within seconds if the Pluto stream locks up (5 or more `RxReadError` events within 1 minute):

```bash
(sudo crontab -l 2>/dev/null | grep -v "RxReadError"; echo '* * * * * [ \$(journalctl -u eastation-bs --since "1 min ago" | grep -c "RxReadError") -ge 5 ] && systemctl restart eastation-bs') | sudo crontab -
```
*(For standalone BlueStation/FlowStation, replace `eastation-bs` with `bluestation-bs`.)*
