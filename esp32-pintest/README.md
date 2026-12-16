# ESP32-C3 Pin Tester

An [ESPHome](https://esphome.io) config that exposes every usable GPIO of an
ESP32-C3 to Home Assistant, so you can check that each pin on a new board works.

Each tested pin gets two entities:

- `GPIOn drive`: a switch that drives the pin high or low.
- `GPIOn read`: a binary sensor that reads the pin's current level.

Pins tested: GPIO 0-10, 20, 21.

Pins skipped:

- GPIO 11-17: connected to the internal flash.
- GPIO 18/19: USB D-/D+, used for flashing and logs.

GPIO 2, 8 and 9 are strapping pins. They are included, but avoid driving them
during reset. GPIO 9 is the BOOT button on most devkits.

## Setup

### 1. Install ESPHome

```sh
brew install esphome
```

### 2. Add your WiFi credentials

Edit `secrets.yaml` (git-ignored) and set:

```yaml
wifi_ssid: "YOUR_SSID"
wifi_password: "YOUR_PASSWORD"
```

The ESP32-C3 supports 2.4 GHz WiFi only.

### 3. Flash the board

Plug the board in with a USB **data** cable. Many cheap cables are power-only.
A C3 with native USB appears as `/dev/cu.usbmodem*`:

```sh
ls /dev/cu.usbmodem*
```

Validate the config, then compile and flash it. The first build is slow because
it downloads the ESP-IDF toolchain.

```sh
esphome config pintest.yaml
esphome run pintest.yaml --device /dev/cu.usbmodem1101
```

After flashing, the command stays attached and prints the board's serial
output, including WiFi connection status. Press Ctrl+C to detach. Add
`--no-logs` to skip this.

If the board doesn't show up as a serial device, hold BOOT (GPIO9), tap RESET,
then release BOOT to enter download mode.

### 4. Add it to Home Assistant

1. Go to **Settings -> Devices & Services**.
2. The **pintest** device should be discovered under ESPHome. Click
   **Configure** to add it.
   - If it isn't discovered, choose **Add Integration -> ESPHome** and enter the
     board's IP address.
3. The device page lists all `drive` switches and `read` sensors.

## Testing the chip

### Loopback test (recommended)

1. Connect two pins with a jumper wire, for example GPIO3 to GPIO4.
2. Toggle `GPIO3 drive` on and off. `GPIO4 read` should follow.
3. Toggle `GPIO4 drive` on and off. `GPIO3 read` should follow.
4. Repeat for every pair of pins until each pin has been checked in both
   directions.

A pin that never follows its partner is dead or damaged. Swap the partner pin
to work out which side is at fault.

### Single-pin check

With no jumper, switch `GPIOn drive` on and check `GPIOn read` reports high.
Switch it off and check it reports low. This confirms the pin's output driver
and input buffer, but not the pad or solder joint. Use a multimeter or an LED
with a resistor on the pin for that.

### Notes

- A pin that reads high with the drive switch off and nothing connected may
  just have a pull-up. This is normal for strapping pins GPIO 2, 8 and 9.
- Because the same pin is used for the drive switch and the read sensor, both
  entities use `allow_other_uses: true` and `input` + `output` mode.

## Testing multiple boards

The MAC address differs per board, so each one appears as a separate device
in Home Assistant. To run several at once, give each a unique name in
`pintest.yaml` (`esphome: name:`), for example `pintest2`, before flashing.

## Troubleshooting

- **No USB device appears:** try another cable, another port, or the
  BOOT + RESET sequence above. Boards with a CH340 or CP210x chip may need a
  driver and appear as `cu.wchusbserial*` or `cu.usbserial*`.
- **Device doesn't appear in Home Assistant:** confirm the credentials in
  `secrets.yaml`, that the network is 2.4 GHz, and check the serial log:
  `esphome logs pintest.yaml --device /dev/cu.usbmodem1101`.
