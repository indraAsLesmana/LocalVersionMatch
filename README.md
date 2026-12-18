# LocalVersionMatch

Send or dump an official Switch 1 game update `.nsp` over an unmodified Nintendo Switch / Switch 2 wirelessly using **Match Version with Local Users**

## Requirements

- **Linux** with **Python 3.12+** (required by [`ldn`](https://github.com/kinnay/LDN))
- **Wi-Fi adapter** supporting passive monitor scan + STA mode
- **Files in `switch/`**:
  - `switch/prod.keys` (for LDN encryption & NSP/firmware decryption)
  - A Switch 1 **firmware `.zip` or extracted firmware folder** inside `switch/` (used to automatically read the `ns` delivery HMAC keys)
- **A valid update `.nsp`** (when sending)

## Setup

Install Python dependencies:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Stop NetworkManager (and `wpa_supplicant` on Ubuntu) before running, and restart them afterwards:

```bash
sudo systemctl stop NetworkManager wpa_supplicant
```

If you use a firewall (e.g. `ufw`), make sure incoming TCP `55556` is allowed on the `ldn` interface so the console's update transfer isn't blocked (`firewalld` is handled automatically).

## Usage

### Send an update

1. On your Switch / Switch 2: highlight the game → press **`+`** → **Software Update** → **Match Version with Local Users** → **Next** → **Create Group**.
2. On Linux:
   ```bash
   sudo -E .venv/bin/python main.py /path/to/update.nsp --phy phy0
   ```
3. Once `Updater` appears in the console's group, select **Start Session**.

### Dump an installed update

1. On your Switch / Switch 2: highlight the updated game → press **`+`** → **Software Update** → **Match Version with Local Users** → **Next** → **Create Group**.
2. On Linux:
   ```bash
   sudo -E .venv/bin/python main.py --dump --phy phy0
   ```
3. Once `Dumper` appears in the console's group, select **Start Session**. (It saves the `.nsp` in the current folder.)

Common options:

```bash
# Scan 5 GHz channels as well, custom lobby nickname
sudo -E .venv/bin/python main.py update.nsp --phy phy0 --channels 1,6,11,36,40,44,48 --nickname "UpdateHost"

# Dump to a specific file with verbose logging
sudo -E .venv/bin/python main.py --dump -o dumped.nsp --phy phy0 -v

# Custom prod.keys / firmware path and verbose logging
sudo -E .venv/bin/python main.py update.nsp --keys ~/prod.keys --firmware ~/Firmware.zip -v
```

## Tested Setup & Notes (Switch 2 + MediaTek MT7922 / `mt7921e`)

Verified end-to-end sending a **944.94 MB** game update (*The Legend of Zelda: Breath of the Wild* `1.6.0` → `1.8.2` on MIG Flash) to a **Switch 2 (`22.1.0`)** at **~18.7 MB/s** using an internal **MediaTek MT7922 (`mt7921e`, `phy0`)** Wi-Fi card while keeping Ethernet (`enp8s0`) online.

### 1. Keep `NetworkManager` / `wpa_supplicant` from hijacking `ldn` (without dropping Ethernet)
If you want to keep `NetworkManager` running for your wired Ethernet connection, `NetworkManager` will otherwise auto-restart `wpa_supplicant` via D-Bus when `ldn` is created and abort the `ch1` scan (`scan aborted: 2412` / `Device or resource busy`).

Before running:
```bash
sudo nmcli device set wlan0 managed no
printf '[keyfile]\nunmanaged-devices=interface-name:ldn;interface-name:ldn-scan\n' | sudo tee /etc/NetworkManager/conf.d/unmanage-ldn.conf
sudo systemctl reload NetworkManager
sudo systemctl mask --now wpa_supplicant
sudo ip link set wlan0 down
```

After finishing, restore Wi-Fi:
```bash
sudo rm -f /etc/NetworkManager/conf.d/unmanage-ldn.conf
sudo systemctl unmask wpa_supplicant
sudo systemctl start wpa_supplicant
sudo nmcli device set wlan0 managed yes
sudo systemctl reload NetworkManager
```

### 2. Allow LDN link-local traffic in `ufw`
```bash
sudo ufw allow from 169.254.0.0/16
```

### 3. Match `prod.keys`, `--firmware`, and `--sys-ver`
- Your Switch 1 `--firmware` dump must match the key generations present in your `prod.keys` (e.g., `Firmware 20.5.0.zip` for `prod.keys` up to keygen `13`, or dump keys with `Lockpick_RCM_PRO` for `20.0.0+`).
- If the target Switch 2 is on a firmware other than `23.0.1` (`0x5C010000`) and stalls after `Start Session` with `LCS <- 0x0b` followed by `2211-0517: The group has been deleted`, pass **`--sys-ver`** matching your Switch 2's firmware (e.g. `--sys-ver 0x58010000` for `22.1.0`):

```bash
sudo -E .venv/bin/python main.py "../switch/The Legend of Zelda Breath of the Wild 1.8.2 [01007EF00011E800][v1048576].nsp" \
  --phy phy0 \
  --keys ../switch/prod.keys \
  --firmware "../switch/Firmware 20.5.0.zip" \
  --sys-ver 0x58010000 \
  -v
```

## Credits

- [kinnay/LDN](https://github.com/kinnay/LDN)
- [Switchbrew](https://switchbrew.org/)
