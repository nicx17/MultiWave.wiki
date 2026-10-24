# Changes in v2

v2 keeps the same hardware, pins and radio message as v1. The receiver went from about 2,100 lines to about 560 by replacing 16 near-identical mode/port blocks with one table of ports and one test engine.

## Fixes

| Problem in v1 | What v2 does |
|:--------------|:-------------|
| Every reading was 3 pins old, because the receiver read one string per step from a full 3-deep radio queue. Hard-coded index offsets hid this. | Empties the radio queue after driving a pin and waits for a fresh string. See [Code Flow](Code-Flow#one-pin-step). |
| Pins not under test were driven LOW, so a shorted cable connected a HIGH output directly to a LOW output. | Only the pin under test is driven. Every other port pin is left floating and the transmitter's pull-downs keep it low. |
| The display was created with reset pin 4, which is the encoder's DT pin. The display library set it to an output, so the encoder could only turn one way. | The display is created without a reset pin. |
| The short test on RJ45 added each reading twice and never reset the total, so it could never pass. | Each reading is counted once. |
| An open conductor was shown as `SHORT` in the short test. | Shown as `NOT CONNECTED`, and it does not fail the short test. |
| Leaving manual mode could leave the mode index out of range, which could crash the board on the next knob press. | Manual mode uses its own pin index. |
| Manual mode on T568A overwrote its screen with `NO DATA RECIEVED` on every pass. | Fixed. |
| Manual mode left a pin HIGH after exiting. | All port pins are released when a test stops. |
| The encoder was checked once per ~800 ms step during a test, so turns were often missed. Inside a test it also turned the other way and could not reach Manual. | The encoder is read by a pin-change interrupt and behaves the same everywhere. |
| The PASS/FAIL result flashed for about 300 ms. | The result of the last sweep stays on the top line while the next sweep runs. |
| The transmitter kept sending its last reading when no port was selected. | It sends nothing, and the receiver shows `NO DATA RECEIVED`. |

## Behaviour changes

- **Wiring mode** now checks that only the expected pin is HIGH. A crossed wire shows `PIN n -> PIN m`, and two pins HIGH shows `SHORTED`. In v1 it was the same as continuity.
- **Manual mode** works on all four ports, not only RJ45. It drives the first pin as soon as it starts.
- **Stopping a test**: press the knob or the port button. Turning the knob still stops the test and changes mode.
- **Each pin step** takes about 600 ms.

## Other clean-up

- No Arduino `String` objects in the receiver, and screen and serial text is kept in flash with `F()`.
- The transmitter debounces its button and only logs to serial when the reading changes.
- The receiver checks that the radio is present at startup.

The original files (`Receiver_v1.cpp`, `Transmitter_v1.cpp`, `README_v1.md`) are still in the repository.
