# Troubleshooting

## The valve never answers

Turn the ESPHome logger up to `VERBOSE` and watch the logs.

**Lots of "Clearing buffer" junk, about 60 bytes per second, before the ESP has sent anything.**
The ESP's RX pin is floating and picking up 60 Hz hum. Either RX or GND isn't connected, or the valve isn't powered. Check pin 1 and GND at the valve end. Nothing else gets through while this is happening.

**Requests go out (`7F:04:00:00:00:08:…`) and nothing comes back.**

- **Measure pin 1 (RX) to GND at the valve.** It should read about 3.3 V. Near 0 V (we read 12 mV) means RX and TX are swapped: ESP TX goes to the tab marked **1 RX**.
- **Phone cords (RJ11/RJ12) are usually reversed end to end.** With both plugs clip-down, the colours run in opposite order. If you wired both ends the same way, pin 1 lands on pin 4 and everything is scrambled. Check each conductor end to end, at the valve side.

**Each request shows up again in the RX log (an 8-byte echo of what you sent).**
TX is coupling into RX, over a long run or a shared cable. On our tank this was harmless: Modbus ignores the echo and the real reply still arrives.

## It answers, then stops

**Bench board with no flame.** A board with no thermopile runs only on the power it takes from the ESP's TX line. It answers for about 60 seconds after power-up, then goes quiet.

- Restarting the ESP brings it back.
- To fully reset it, remove the ESP's power for **30 s or more**. The valve's 220 µF capacitor keeps it alive through a quick reboot.

On a lit tank this doesn't happen.

**A couple of short "Missing replies" blips a day is normal.** `Valve link` shows `No reply` only after 25 s of silence.

## Temperatures

**A single crazy reading, like 7000 °F.** This is a probe glitch. The example config drops anything above 250 °F, and a median of 3 removes single spikes.

**The tank "drops" to the 80s after a bath.** The valve's sensor is low in the tank, near the cold inlet. The top of the tank is still hot, so this is normal. It recovers once the burner has run.

**The temperature sits flat and the burner doesn't fire.** Check whether a setback is active before blaming the valve. An idle tank at its setback looks exactly like this.

## Pilot and lighting

- **Pilot out:** Heating stays on, and Solenoid Drive Voltage reads 0 V. A lit pilot gives about 1.6 V.
- **Relight with the ESP cable unplugged.** While the ESP feeds the valve's logic, the LED and the "low thermopile" flag don't reflect the pilot. The valve may also show flash code 8 ("power not decaying with the knob at OFF"), which can interfere with relighting. Plug the cable back in once the pilot is lit and the valve shows its normal status.
- **To shut the tank off,** turn the knob to OFF. A setback of 55 °F (the minimum) is the closest thing to "off" from Home Assistant, good for vacations.

## WV8840B bench board

The older B board talks and accepts setback writes: we read back 60 °F after writing it. But it returns Modbus exception 2 for bank 0 registers 8–14, so the setpoint readback and a few other sensors stay empty. The WV8840C returns all of them.

## ESPHome / Home Assistant

- **Don't leave `esphome logs` sessions running.** If a log session gets orphaned (for example, a `timeout` wrapped around `docker exec`), it keeps holding one of the ESP's API connection slots. Enough of them locked Home Assistant out of the device. Run any timeout inside the container.
- **Replacing a package's list in ESPHome.** Under `!extend`, lists **append**. To replace a sensor's filters, extend the same id twice: first with `filters: !remove`, then with the new list. The example config does this for the tank temperature.
