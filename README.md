# P-NUT

**PoE Network UPS Tools Bridge**

P-NUT is an ESPHome-based firmware that bridges a USB HID UPS device to the network via the NUT (Network UPS Tools) protocol. It enables network monitoring and control of non-network-managed UPS devices using PoE-powered ESP32-P4 hardware.

## Purpose

Provides NUT server access to a USB HID UPS over PoE Ethernet, eliminating the need for a dedicated host machine to run NUT. Serves the UPS's variables, status and instant commands via the standard NUT protocol on port 3493.

## Status

- **M5Stack Unit PoE-P4:** working with a CyberPower OR2200PFCRT2U (USB ID 0764:0601, firmware CRBA101#B15).
- **Waveshare ESP32-P4-ETH:** configuration updated to the same component, compile-tested only.

## Hardware

| File | Board | Notes |
|---|---|---|
| `p-nut_m5stack.yaml` | M5Stack Unit PoE-P4 (U213) | Dedicated USB Host port for the UPS, separate USB-C port for flashing and logs |
| `p-nut_waveshare.yaml` | Waveshare ESP32-P4-ETH with PoE module | Single USB OTG port, used for both flashing and the UPS connection |

Both use the IP101GRI Ethernet PHY with identical pin assignments (MDC=GPIO31, MDIO=GPIO52, CLK=GPIO50, RST=GPIO51).

M5Stack Unit PoE-P4 as tested:
- ESP32-P4 **revision v1.3**, 16 MB flash. Chips below revision 3 need `engineering_sample: true`; a revision-3 build (e.g. board `esp32-p4_r3-evboard`) does not boot on them.
- The USB-C port shows up on the build host as Espressif USB Serial/JTAG (303a:1001), e.g. `/dev/ttyACM0`.

Connect the UPS via USB-B to USB-A/C cable to:
- **M5Stack**: the USB Host port
- **Waveshare**: the USB OTG port (disconnect during firmware flashing)

## Dependencies

### External component

The `nut` component comes from LostSynapse/esphome-nut on Forgejo, a fork of [Ulrar/esphome-nut](https://github.com/Ulrar/esphome-nut):

```yaml
external_components:
  - source:
      type: git
      url: https://git.lost-synapse.com/LostSynapse/esphome-nut.git
      ref: initial
    components: [nut]
```

It contains NUT's own HID report descriptor parser and its vendor tables, so values match NUT's `usbhid-ups` driver. Changes in the fork:
- CyberPower table ported from NUT 2.8.5 `cps-hid.c` (variables, status bits, instant commands, report descriptor fixes), chosen by USB vendor ID. Other vendors use the Eaton/MGE table.
- USB fixes that CyberPower needs: standard descriptor requests addressed to the device, GET_REPORT requests the Feature report.
- USB detach handling: while the UPS is unplugged, UPS queries answer `ERR DATA-STALE`; it is picked up again automatically.
- `LIST VAR` no longer contains error lines for variables the UPS lacks.

The component is licensed GPL-2.0-or-later; see its repository.

## Prerequisites

### ESPHome

Tested with ESPHome 2026.11.2.

Install ESPHome in a Python virtual environment:

```bash
python3 -m venv ~/esphome-venv
source ~/esphome-venv/bin/activate
pip install esphome
```

Add to shell profile for persistent activation:

```bash
echo "source ~/esphome-venv/bin/activate" >> ~/.bashrc
```

### secrets.yaml

Create `secrets.yaml` in the project directory (this file is gitignored and must never be committed):

```yaml
api_key: "your_32_byte_base64_key_here"
ota_password: "your_ota_password_here"
nut_username: "your_nut_username"
nut_password: "your_nut_password"
```

Generate a valid API key:

```bash
python3 -c "import base64, os; print(base64.b64encode(os.urandom(32)).decode())"
```

## Network

Devices default to DHCP. To set static address, add the following to your p-nut_xxxxxx.yaml and complete for your network:

```yaml
manual_ip:
    static_ip: 192.168.x.x
    gateway: 192.168.x.x
    subnet: 255.255.255.0
```

## Compile

Compile without hardware present to validate configuration:

```bash
esphome compile p-nut_m5stack.yaml
```

```bash
esphome compile p-nut_waveshare.yaml
```

## Flash

Connect via the USB-C (M5Stack) or OTG (Waveshare) port, then flash:

```bash
esphome upload p-nut_m5stack.yaml
```

```bash
esphome upload p-nut_waveshare.yaml
```

The M5Stack resets into download mode over USB Serial/JTAG on its own. If an upload cannot connect, enter download mode by hand:
- **M5Stack Unit PoE-P4**: Hold side button for 3 seconds until green LED lights
- **Waveshare ESP32-P4-ETH**: Hold BOOT button, press RESET, release BOOT

Subsequent updates can be performed OTA once the device is on the network.

## Monitor

```bash
esphome logs p-nut_m5stack.yaml
```

## NUT Client Configuration

Point NUT clients at the device IP on port 3493. The UPS name is `ups`.

- Reading variables (`LIST VAR`, `GET VAR`) needs no login.
- Instant commands (`INSTCMD`) need `nut_username` / `nut_password`.
- `FSD` needs a separate primary login, set with `primary_username` / `primary_password` in the `nut:` block; without it FSD is refused.

Example `/etc/nut/upsmon.conf`:

```
MONITOR ups@<device-ip>:3493 1 <nut_username> <nut_password> secondary
```

## Exposed Entities

UPS data is served over NUT (for Home Assistant, use its NUT integration). The ESPHome API exposes only:
- Device Uptime
- ESPHome Version

## Notes

- The vendor table is chosen from the USB vendor ID: CyberPower (0764, and Cyber Energy 0483:a430) uses NUT's CyberPower table, everything else NUT's Eaton/MGE table.
- Instant commands depend on the UPS. On the OR2200PFCRT2U: battery tests, `load.off.delay` / `load.on.delay` (60 s / 120 s), `shutdown.stop` and the beeper commands. `load.off.delay` switches the UPS outputs off.
