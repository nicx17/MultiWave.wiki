# MultiWave Wiki

MultiWave is a wireless multi-cable tester for **RJ45**, **RJ11** and **BNC** cables. It is built from two boxes, one at each end of the cable under test.

| Box | Role | Code |
|:----|:-----|:-----|
| **Receiver** | The main unit. Drives one conductor of the cable HIGH at a time, compares what reached the other end, and shows the result on a 1.3" OLED and an 8 LED array. Controlled with a rotary encoder and a port button. | [`Receiver_v2.cpp`](https://github.com/nicx17/MultiWave/blob/main/Receiver_v2.cpp) |
| **Transmitter** | The far end. Reads the 8 conductor inputs, shows them on its own 8 LED array and sends them to the receiver over an nRF24L01+PA+LNA radio. | [`Transmitter_v2.cpp`](https://github.com/nicx17/MultiWave/blob/main/Transmitter_v2.cpp) |

```mermaid
flowchart LR
  RX["Receiver box"] -- "drives one conductor HIGH" --> CABLE(["Cable under test"])
  CABLE -- "voltage at far end" --> TX["Transmitter box"]
  TX -- "radio: 8 chars, every 50 ms" --> RX
```

## Test modes

| Mode | What it checks |
|:-----|:---------------|
| **Continuity** | Each conductor reaches the other end. |
| **Short** | No conductor is connected to another one. |
| **Wiring** | Each pin lands on the same pin at the other end. A crossed wire shows which pin it went to. |
| **Manual** | The rotary encoder picks which pin is set HIGH, and the screen shows the far end live. |

## Pages

- [Code Flow](Code-Flow): diagrams of how the v2 firmware works
- [Building the Firmware](Building-the-Firmware): board setting, libraries and pin map
- [Changes in v2](Changes-in-v2): what changed from the v1 code and why

The [README](https://github.com/nicx17/MultiWave#readme) covers the hardware, the components list and the circuit diagrams.
