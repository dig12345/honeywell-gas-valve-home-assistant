# ESP32 hookup for Resideo / Honeywell WV8840 gas water heater valves

This repo shows how to wire an ESP32 to the **COM port** of a Resideo / Honeywell WV8840 gas water heater control so Home Assistant can read it and set the tank temperature. It also covers what the readings mean on a real tank.

The protocol work and the ESPHome driver are **Russ Dill's**: [github.com/russdill/resideo](https://github.com/russdill/resideo) (MIT). Read his [PROTOCOL.md](https://github.com/russdill/resideo/blob/main/PROTOCOL.md) for the register map. This repo adds:

- **Wiring:** pinout, diagrams and photos.
- **An example config:** a ready-to-flash ESPHome config for a classic ESP32, with link-health sensors.
- **Home Assistant extras:** alarms (pilot out, comms down, not recovering), a dashboard and a weekly schedule.
- **Field notes:** what the readings mean on a real tank.

<img src="photos/valve-front.jpg" width="480" alt="Honeywell WV8840 gas control valve on a water heater. The COM port is the small white socket at the bottom centre.">

*This is the valve. The **COM** port is the small white socket at the bottom centre, between the igniter socket (left) and the red/white thermopile socket (right).*

![Wiring](docs/wiring.svg)

## Tested on

| | |
|---|---|
| Valve | **WV8840C1605** (natural gas, SW 1.1) on a 50 gal tank. In daily use since 2026-11-30. |
| Bench | A salvaged **WV8840B** board, pictured below. It talks, with some limits (see [troubleshooting](docs/troubleshooting.md#wv8840b-bench-board)). |
| ESP | Classic ESP32 dev board (`esp32dev`). ESPHome 2026.11 and 2026.12. |

Other Resideo / Honeywell / Bradford White controls of the same family (WV8840x, WT8840, WV8860) probably use the same port, but only the two above were tried here.

## ⚠️ Read this first

- **Gas appliance.** This plugs into the factory accessory port, the one Bradford White's ICON accessory module uses. Nothing on the gas control is modified, cut or soldered. Keep it that way.
- **Write setback only.** That's all this setup needs. The package also exposes a **"Leak Detected"** switch that locks the valve out. The example config hides it from Home Assistant.
- You do this at your own risk. Check your heater's warranty and local code.

## Parts

| Part | Notes |
|---|---|
| ESP32 dev board + USB power supply | Any classic ESP32 or ESP32-C3. Powered on its own, not by the valve. |
| Mating plug for the card edge | **Molex 93050-0001** (DigiKey 23-0930500001-ND). It's an IDC plug: 22–24 AWG wire presses in, with no crimping or soldering. Alternative: TE 1-2391423-3. The original is a Lumberg RAST 2.5 3512 03. Check the orientation: the plug may not be keyed for this port. |
| 3-conductor cable | Cat5/Cat6 works well. Pair each signal with a ground. A 30 ft run is fine at 2400 baud. |
| 1 kΩ resistor (optional) | Only for long runs. It goes in series on the valve-TX → ESP-RX wire, at the ESP end. |

Don't use Dupont/jumper sockets on the tabs. They're made for square pins and won't grip a flat card edge.

## The COM port

<img src="photos/com-port-closeup.jpg" width="520" alt="COM port tabs E5 labelled 1 RX TX GND">

Three tabs on the board's edge, labelled **`1 RX | TX | GND`** (marked E5). Directions are from the valve's side:

![Connector](docs/connector.svg)

| Valve tab | Connects to | Notes |
|---|---|---|
| **1 RX** | ESP **TX** (GPIO17) | Also **powers the valve's logic**. The board feeds itself from this line through its own diode, 15 Ω and 220 µF, so inrush can reach about 220 mA. **No resistor on this wire.** |
| **TX** | ESP **RX** (GPIO4) | Idles at about 3.3 V. |
| **GND** | ESP **GND** | |

It's 3.3 V logic at 2400 baud with IrDA-style pulses, so no level shifter is needed. The `irda_uart` component sets up the ESP32's UART hardware for this.

**ESP pins.** The driver uses two UARTs: one transmit-only and one receive-only. The receive UART still needs a TX pin assigned, so give it a spare GPIO and leave it unconnected.

| Board | TX → valve RX | RX ← valve TX | Dummy TX (unconnected) |
|---|---|---|---|
| Classic ESP32 (this repo) | GPIO17 | GPIO4 | GPIO26 |
| ESP32-C3 (upstream defaults) | GPIO4 | GPIO5 | GPIO9 |

Any free pins work on a classic ESP32. Avoid the strapping pins (0, 2, 5, 12, 15) and the flash pins (6–11). If your module is a WROVER, don't use 16/17 either.

**Quick check with a multimeter,** ESP powered, at the valve end:

- **Pin 1 (RX) to GND: about 3.2–3.3 V.** About 0 V (we read 12 mV) means RX and TX are swapped.
- **TX to GND: about 3.3 V.**
- **GND to ESP GND: about 0 Ω,** measured with the ESP unplugged.

On an installed valve, look for the **COM** label on the housing. The port is there for the plug-in accessory module, so you shouldn't need to open the valve.

## ESPHome

1. Copy [`esphome/water-heater.yaml`](esphome/water-heater.yaml) into your ESPHome folder.
2. Add `water_heater_api_key`, `water_heater_ota_password` and `fallback_ap_password` to your `secrets.yaml`, then flash.
3. In Home Assistant, **enable the entities the package hides by default**: *Solenoid Drive Voltage*, *Problem*, *Control State*, *Heating*, *Status* and *Low thermopile voltage*. You'll want them. Go to Settings → Devices → Water Heater → entities.

What the example adds to the upstream package:

| Entity | Meaning |
|---|---|
| **Valve link** | `OK`, `Missing replies` (some of the last 30 polls unanswered) or `No reply` (nothing for 25 s). |
| **Valve missed replies** | How many of the last 30 status polls (polled every 10 s) got no answer. |
| **Valve reply** | On/off for each poll. As a 1-hour history graph it reacts right away when you plug or unplug things. |
| **Valve connected** | Answered in the last 25 s. |
| Tank temperature filter | Median of 3, published every 30 s, >250 °F dropped. The package's moving average lagged about 10 min, and it dragged one-off garbage readings out for minutes. |
| "Leak Detected" switch | Hidden from Home Assistant, as explained above. |
| Restart button | If the valve stops answering, a restart re-powers its logic. |

The example validates on ESPHome 2026.12 with `framework: esp-idf`, which is what upstream uses. Our tank's ESP runs `arduino` and works too.

## What the readings mean

These were learned the hard way on a live tank:

- **"Heating" = the valve is *calling* for heat, not that there's flame.** With the pilot out, it sits at Heating = on forever while the tank cools.
- **Solenoid Drive Voltage is the real pilot indicator.** The thermopile makes this voltage.

  | Condition | Reading |
  |---|---|
  | Pilot lit, idle | about 1.6 V |
  | Burner running | sags to about 1.3 V |
  | Just relit | starts about 1.1 V, rises over a minute |
  | **Pilot out** | **0 V** |

- **The ESP keeps the valve's logic powered.** So the valve's own "low thermopile" flag and its LED blink codes no longer reflect the pilot. The LED also behaves differently with the ESP attached. **Relight the pilot with the ESP cable unplugged** so the valve's normal lighting cues work, then plug it back in.
- **Control State** is Off, Pilot or On. With the knob at Off or Pilot, the dial register reads 0 or 1, and the package shows the dial as *unknown*. That's expected.
- **Temperature Control Setting** is the knob. **Temperature Setting** is the setpoint the valve is actually using, which is the knob or your setback.
- **The tank sensor is in the lower tank.** A big bath pulls it down to 70–95 °F while the top of the tank is still hot. The burner brings it back in 25–35 min on our tank; very big draws took 40–90 min.

Normal numbers from our tank, at a 130 °F setpoint:

| | |
|---|---|
| Idle tank temperature | 130–133 °F |
| Standby loss | about 2 °F in 7 h |
| Burn length | 6–35 min for normal use |
| Valve link | a couple of short "Missing replies" blips a day is normal |

## Controlling the temperature

Home Assistant can't turn the knob. It sets the valve's **setback temperature** (55–155 °F). While the **Enable Setback Temperature** switch is on, the valve holds that instead of the knob setting.

- **Lowering works.** The burner stops at once, and refires about 10 °F below the new target.
- **Raising above the knob is not verified.** Turn the knob to the hottest you'd ever want (ours stays at 155 °F, the max) and lower from Home Assistant.
- When the setback goes up, the valve ramps its setpoint up gradually instead of jumping.

The package also creates a `water_heater` entity whose target temperature writes the setback.

## Home Assistant extras

| File | What it does |
|---|---|
| [`home-assistant/alarm.yaml`](home-assistant/alarm.yaml) | A template sensor plus an automation. Alerts for: ESP offline, valve not answering, valve fault code, **pilot out** (knob on + 0 V for 5 min), **burner not recovering** (calling for heat > 60 min), and tank under 100 °F for an hour. Re-alerts every 2 h, and sends an all-clear only after a real alert. |
| [`home-assistant/dashboard.yaml`](home-assistant/dashboard.yaml) | Live status, link health, pilot power, a 24 h graph and setback controls. |
| [`home-assistant/schedule-example.yaml`](home-assistant/schedule-example.yaml) | A weekly schedule: hotter on weekday evenings and weekends. It re-checks every 5 min, so a restart never strands it. |

One caveat: the "not recovering" timer uses the Heating entity's last change, so a Home Assistant restart resets it.

## Troubleshooting

See [docs/troubleshooting.md](docs/troubleshooting.md). It covers no replies, junk bytes, swapped wires, reversed phone cords, the bench board's one-minute timeout, and relighting.

## Photos

| | |
|---|---|
| <img src="photos/valve-board.jpg" width="420" alt="WV8840B control board"> | <img src="photos/valve-label-model.jpg" width="300" alt="WV8840C1605 label"> |
| Salvaged WV8840B control board, out of its housing. The COM tabs are bottom left. | The valve on the tank. |

## License

MIT, see [LICENSE](LICENSE). The ESPHome driver and protocol are Russ Dill's [resideo](https://github.com/russdill/resideo) (MIT), pulled in as an ESPHome package rather than copied here.
