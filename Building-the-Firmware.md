# Building the Firmware

## Board

Both boxes use the **Arduino Mega or Mega 2560** board setting in the Arduino IDE. The transmitter's Mega 2560 Pro uses the same setting.

## Libraries

| Library | Where to get it |
|:--------|:----------------|
| RF24 | Library Manager |
| ezButton | Library Manager |
| Adafruit GFX Library | Library Manager |
| Adafruit_SH1106 | Not in the Library Manager. Download it from [wonho-maker/Adafruit_SH1106](https://github.com/wonho-maker/Adafruit_SH1106) and put the folder in `Arduino/libraries`. |

The "Adafruit SH110X" library in the Library Manager is a different library and will not compile with this code.

## Opening the code in the Arduino IDE

The Arduino IDE only opens a `.ino` file that sits in a folder with the same name. Copy each file like this:

```
Receiver_v2/Receiver_v2.ino        ← copy of Receiver_v2.cpp
Transmitter_v2/Transmitter_v2.ino  ← copy of Transmitter_v2.cpp
```

The v1 files (`Receiver_v1.cpp`, `Transmitter_v1.cpp`) are kept in the repository for reference and build the same way.

## Receiver pin map

| Function | Mega pin(s) |
|:---------|:------------|
| Port button (to GND, internal pull-up) | 22 |
| Rotary encoder CLK / DT / SW | 10 / 4 / 8 |
| nRF24 CE / CSN | 2 / 11 |
| nRF24 SPI (MISO / MOSI / SCK) | 50 / 51 / 52 |
| OLED I2C (SDA / SCL), address `0x3C` | 20 / 21 |
| LED array, slots 0–7 | 40, 38, 36, 34, 32, 26, 28, 24 |
| RJ45 drive pins, slots 0–7 (shown as pins 8–1) | 23, 25, 27, 29, 33, 37, 39, 41 |
| BNC drive pins, slot 3 (GND) / slot 4 (signal) | 47 / 45 |
| RJ11 drive pins, slot 3 / slot 4 | 44 / 46 |

Pin 10 is used for the encoder because it has a pin-change interrupt (`PCINT4`). The OLED's reset line is not connected to the Mega; v1 passed pin 4 to the display library, which took over the encoder's DT pin.

## Transmitter pin map

| Function | Mega pin(s) |
|:---------|:------------|
| Port button (external pull-down, HIGH = pressed) | 36 |
| nRF24 CE / CSN | 35 / 33 |
| Conductor inputs, slots 0–7 (external pull-downs) | 2, 3, 4, 5, 6, 7, 8, 9 |
| LED array, slots 0–7 | 12, 14, 16, 18, 20, 22, 24, 26 |
| Port LEDs: RJ45 / RJ11 / BNC | 13 / 15 / 17 |

RJ11 and BNC are read through inputs 5 and 6 (slots 3 and 4), the same inputs as the middle pair of the RJ45 port.

## Radio settings

| Setting | Receiver | Transmitter |
|:--------|:---------|:------------|
| Address | `"00001"` (reading pipe 1) | `"00001"` (writing pipe) |
| Power level | `RF24_PA_LOW` | `RF24_PA_MIN` |
| Payload | 32 bytes static, first 8 bytes are `'0'`/`'1'` | Sends 8 chars + NUL |

If the receiver cannot find its radio at startup it shows `RADIO NOT FOUND` and stops.
