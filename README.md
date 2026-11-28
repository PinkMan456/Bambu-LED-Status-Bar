# Bambu LED Status Bar

An ESP32 that talks **directly** to your Bambu Lab printer over MQTT (LAN Mode) and turns
a WS2811 LED strip into a progress/status bar. No Home Assistant, no WLED, no cloud —
just the ESP32 and the printer. It's the successor to
[Bambu Lab P2S LED Progress/Status Bar](https://makerworld.com/en/models/2172105-bambu-lab-p2s-led-progress-status-bar-ha-mqtt),
which needed a whole ESP32 + WLED + Home Assistant automation stack to do the same thing.
The MakerWorld page also has the 3D-printable LED mount, wiring guide and parts list.
If you'd rather run the Home Assistant + WLED version instead, see
[Bambu Lab LED Status Bar - HomeAssistant V2.pdf](docs/Bambu%20Lab%20LED%20Status%20Bar%20-%20HomeAssistant%20V2.pdf).

> **Status: work in progress.** This was a project to learn and have fun with —
> I know my way around a lot of this stuff but I'm not good with coding, so
> AI (Claude) did the actual development here. Even with that help it took a good while
> to get to something stable and easy enough for someone else to replicate. It works, but
> expect rough edges. Ideas, suggestions and improvements are very welcome — open an
> issue or a PR.

## What it does

- Connects straight to the printer's LAN Mode MQTT broker (TLS, port 8883). That's it —
  no Bambu Studio, no Handy app, nothing else running.
- Web-based setup wizard for WiFi + printer discovery. No credentials baked into the
  firmware, no recompiling every time you want to point it at a different printer.
- 6 printer states, each with its own LED animation (idle, calibrating, printing, paused,
  finished, error). "Calibrating" covers heating, homing, leveling and filament changes —
  anything that isn't idle, actively extruding, paused, done, or errored.
- Colors and brightness are editable live from the web UI — no need to touch the code.
- Dims itself when the printer's chamber light is off, and just holds its last known
  state if it loses contact with the printer instead of flashing something alarming.
- A finished print goes back to idle on its own after a bit, instead of sitting there
  green forever.
- There's a little diagnostics log built into the web UI so you can see what the
  firmware's doing without dragging out a USB cable and PlatformIO.
- Flashes over plain USB. No app, no account, no subscription.

## Hardware

- Any ESP32-WROOM-32 DevKit works (don't need PSRAM or anything fancy).
- A WS2811 strip (WS2812/compatible too, just flip `LED_COLOR_ORDER`) — 10 segments by
  default, one per 10% of print progress.

### Wiring it up

For the full wiring diagram, photos, parts list and mounting the strip on the printer,
see [Bambu Lab LED Status Bar - Wiring.pdf](docs/Bambu%20Lab%20LED%20Status%20Bar%20-%20Wiring.pdf).

| Strip | ESP32 |
|---|---|
| **DIN** (data) | GPIO16 |
| **GND** | Any GND pin — they're all the same net |
| **+5V** | ESP32's 5V/VIN pin, or a separate 5V supply — see below |

- Toss a ~300-500Ω resistor in series on the data line, right before the first LED, if
  you get flicker or a weird color on that first pixel.
- Colors look wrong/swapped? Flip `LED_COLOR_ORDER` from `RGB` to `GRB` in
  [AppConfig.h](include/AppConfig.h).
- **Power**: we measured ~270mA peak for 10 LEDs at full brightness, which a normal USB
  port handles fine — you can power the whole thing off the ESP32's own USB. If you do
  use a separate 5V supply (say, for a longer strip), just make sure its GND is tied to
  the ESP32's GND too. Skipping that shared ground is a good way to get flaky data and a
  confusing debugging session.

## Flashing from your browser (recommended)

Don't need PlatformIO, drivers, or to pick a firmware file — the installer pulls the
