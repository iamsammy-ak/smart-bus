# Smart Bus

A bus-stop assistance system for Raspberry Pi. The **bus-side Pi** displays the
next stop on a 16×2 RGB I²C LCD and plays a localized audio announcement when
approaching. A **stop-side Pi** runs the MQTT broker. Both ends discover each
other on the LAN via mDNS/Avahi and reconnect automatically.

## What's in this repo

This is the **bus-side** codebase. It runs on the Pi mounted in the bus.

| File | Purpose |
| --- | --- |
| `bus_display.py` | Main service: LCD + RGB backlight + MQTT + audio playback |
| `debug_mqtt.py` | Standalone MQTT subscription debug tool |
| `lcd_test.py` / `lcd_simple.py` | Low-level LCD + RGB driver sanity tests |
| `test_*.py` | Per-feature smoke tests (chars, lines, audio, both lines, etc.) |
| `bus-display.service` | systemd unit for running `bus_display.py` at boot |
| `autostart_bus.sh` | Optional desktop autostart wrapper |
| `audio/` | Pre-recorded English (`en_*`) and Italian (`it_*`) line announcements |
| `SETUP_GUIDE.md` | Full system architecture, install, networking, and troubleshooting guide |

## How it works (short version)

1. On boot, the service starts `bus_display.py`.
2. The Pi advertises itself over mDNS (`_smartbus._tcp`) and discovers the MQTT
   broker on the stop-side Pi (`_mqtt._tcp`).
3. It subscribes to `bus-assistance/<bus>/request` and shows a status screen
   on the LCD ("Smart Stop Ready" / "Yellow team").
4. When a request arrives, the bus name + stop number is rendered on the LCD
   and the matching audio file (`audio/<lang>_line_<N>.<wav|mp3>`) is played on
   the USB speaker.
5. If the network or broker IP changes, the next mDNS scan picks it up and
   reconnects automatically.

For the full architecture, message flow, install steps, and troubleshooting,
see **[`SETUP_GUIDE.md`](SETUP_GUIDE.md)**.

## Requirements

- Raspberry Pi (any model with I²C + USB audio)
- 16×2 RGB character LCD over I²C (addresses `0x3E` LCD, `0x62` RGB backlight)
- USB speaker on `plughw:1,0`
- Python 3 + `paho-mqtt`, `smbus2`
- `avahi-daemon` for mDNS
- A second Pi on the same LAN running the stop-side service + MQTT broker
  (the `smartbus` Stop Pi code lives in a sibling repo)

## Quick start

```sh
# Install dependencies
sudo apt install -y python3-pip avahi-daemon
pip3 install paho-mqtt smbus2

# Copy the service unit and enable it
sudo cp bus-display.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now bus-display.service

# Watch logs
journalctl -u bus-display.service -f
```

The full step-by-step is in `SETUP_GUIDE.md` §7.

## Configuration

Tweak the constants near the top of `bus_display.py`:

| Constant | Meaning | Default |
| --- | --- | --- |
| `STOP_NAME` | Stop shown on the LCD | `Piazza Castello` |
| `TIMER_SEC` | Seconds before returning to idle | `30` |
| `INIT_VOLUME_PCT` | USB speaker volume at startup | `60` |
| `AUDIO_DIR` | Where announcement files live | `/home/s4mpie2/smartbus/audio` |
| `DISCOVERY_SERVICE` | mDNS service we advertise | `_smartbus._tcp` |
| `MQTT_DISCOVERY_SVC` | mDNS service we look for | `_mqtt._tcp` |

## License

Private project — no license specified yet.
