# Pluto Nano / Pluto+ (AD9363) on TETRA (EA Station / BlueStation / FlowStation)

Complete, field-tested guide and firmware links to run **Pluto Nano / Pluto+ (Zynq Z7010 / AD9363)** as a **TETRA Base Station (BS)** on **Raspberry Pi 4** with **EA Station Multi**, **BlueStation**, or **FlowStation**.

> **Tested & verified by YO8TNC** (`438.025 MHz` DL / `433.025 MHz` UL, TetraPack / Brew) with **Motorola MTP3350** and **Motorola MXP600**.

---

## Step 1: Download & Flash the Custom Pluto Firmware (`pluto.itb`)

The stock Pluto Nano firmware lacks hardware TDMA sample timestamping (`Timestamps: NO`). You must flash the custom `pluto.itb` image (with `axi-tdd` and FPGA timestamp support):

* **Direct Firmware Download (`pluto.itb` v0.39-release):**  
  [Download pluto.itb](https://github.com) *(or download `pluto.itb` directly from the files in this repository)*

### How to flash `pluto.itb` onto Pluto Nano:
1. Connect the Pluto Nano **`SLAVE`** micro-USB port to your PC (do **not** use the `UART` port).
2. Wait for the **`PlutoSDR`** USB mass-storage drive to appear on your PC.
3. Copy **`pluto.itb`** into the root folder of the `PlutoSDR` drive.
4. **Safely Eject** the `PlutoSDR` drive from Windows/Linux (**do NOT unplug the USB cable yet!**).
5. Wait **3–4 minutes** while the Pluto LED blinks rapidly during QSPI flash programming. Once the LED returns to its normal heartbeat blink, unplug and reconnect the Pluto Nano.

---

## Step 2: Build & Install `SoapyPlutoSDR-ts` on Raspberry Pi 4

On your Raspberry Pi running **EA Station**, **BlueStation**, or **FlowStation**, compile the `sdr_gadget_timestamping` branch of `pgreenland/SoapyPlutoSDR` so SoapySDR enables `Timestamps: YES` and `IP direct mode`:

```bash
# 1. Install build dependencies
sudo apt update && sudo apt install -y git cmake g++ libsoapysdr-dev libiio-dev libad9361-dev

# 2. (Optional) Backup existing SoapyPlutoSDR module
mkdir -p ~/driver-backup
cp /usr/local/lib/SoapySDR/modules0.8/libPlutoSDRSupport.so ~/driver-backup/ 2>/dev/null || true

# 3. Clone and build the timestamping branch
cd ~
git clone https://github.com -b sdr_gadget_timestamping SoapyPlutoSDR-ts
cd SoapyPlutoSDR-ts
mkdir build && cd build
cmake ..
make -j4
sudo make install
sudo ldconfig
```

### Verify Hardware Timestamping
Plug the Pluto Nano **`SLAVE`** port into a **black USB 2.0 port** on the Raspberry Pi 4 and run:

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
