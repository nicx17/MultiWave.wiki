# Code Flow

How the v2 firmware tests a cable: the receiver drives one conductor at a time, the transmitter reports what reached the far end, and the receiver compares the two.

| Constant | Value | Where | Meaning |
|:---------|------:|:------|:--------|
| `SETTLE_MS` | 60 ms | Receiver | Wait after driving a pin before trusting the radio |
| `RX_TIMEOUT_MS` | 400 ms | Receiver | Give up waiting for a fresh string (`NO DATA`) |
| `HOLD_MS` | 400 ms | Receiver | How long each pin's result stays on screen |
| `SAMPLE_MS` | 50 ms | Transmitter | How often the inputs are read and sent |

## Overview

Two boxes, two links between them. The cable carries a voltage one way; the radio carries the reading back.

```mermaid
flowchart LR
  subgraph RX["Receiver box"]
    direction TB
    IN["Encoder + port button"] --> ENG["Test engine"]
    ENG --> UI["OLED + 8 LEDs"]
  end
  subgraph TX["Transmitter box"]
    direction TB
    PINS["8 inputs with pull-downs"] --> STR["Build string"]
    STR --> TLED["8 LEDs"]
  end
  ENG -- "drives one conductor HIGH" --> CABLE(["Cable under test"])
  CABLE -- "voltage at far end" --> PINS
  STR -- "radio: 8 chars, every 50 ms" --> ENG
```

The radio message is the same in v1 and v2: eight `'0'`/`'1'` characters, one per transmitter input, sent to address `"00001"`. Either v2 box works with the other box still on v1.

## One pin step

This is the mechanism the whole test depends on: the receiver throws away anything measured before the pin went HIGH, then uses the next string that arrives.

```mermaid
sequenceDiagram
  participant R as Receiver
  participant C as Cable
  participant T as Transmitter
  R->>C: pin HIGH, other pins floating
  R->>R: LEDs show expected string
  loop every 50 ms
    T->>C: read 8 inputs
    T-->>R: radio string
  end
  Note over R: SETTLE 60 ms
  R->>R: flush_rx() drops queued strings
  T-->>R: next string, measured after pin went HIGH
  R->>R: evaluate(mode, string, slot)
  Note over R: HOLD 400 ms, then next pin
```

v1 read one string per step from a 3-deep radio queue that was always full, so every reading was three pins old. v1 hid this with hard-coded index offsets. v2 empties the queue instead, so `SENT` and `RECV` on screen belong to the same pin.

## Receiver loop

`loop()` never blocks. It reads the inputs, decides who owns them this pass, and either runs the active test or redraws the menu.

```mermaid
flowchart TD
  L0(["loop()"]) --> L1["Read knob, port button, encoder steps"]
  L1 --> D1{"Manual test running?"}
  D1 -- yes --> M1{"Knob pressed?"}
  M1 -- yes --> STOP["stopTest: release pins, LEDs off"]
  M1 -- no --> M2{"Port pressed?"}
  M2 -- yes --> M3["Next port, drive its first pin"]
  M2 -- no --> M4["runManual(steps)"]
  D1 -- no --> E1{"Encoder turned?"}
  E1 -- yes --> E2["stopTest, change mode"]
  E1 -- no --> P1{"Port pressed?"}
  E2 --> P1
  P1 -- yes --> P2["stopTest, next port"]
  P1 -- no --> K1{"Knob pressed?"}
  P2 --> K1
  K1 -- "yes, test running" --> STOP
  K1 -- "yes, idle" --> START["startTest()"]
  K1 -- no --> A1{"Automatic test running?"}
  START --> A1
  A1 -- yes --> AUTO["runAutomaticTest()"]
  A1 -- no --> MENU{"Idle and menu out of date?"}
  STOP --> MENU
  MENU -- yes --> DRAW["drawMenu()"]
```

Encoder steps come from a pin-change interrupt on pin 10 (`PCINT4`), which counts each CLK rising edge into `encoderDelta`. The loop takes and clears that count once per pass, so no detent is lost while the display or radio is busy.

## Test engine

Continuity, Short and Wiring share one state machine in `runAutomaticTest()`. Each pass of `loop()` advances it by at most one state.

```mermaid
stateDiagram-v2
  direction LR
  state "Sweep done" as SWEEP
  [*] --> DRIVE : startTest()
  DRIVE --> SETTLE : pin HIGH, LEDs set
  SETTLE --> AWAIT : 60 ms, flush_rx()
  AWAIT --> HOLD : fresh string, evaluate
  AWAIT --> HOLD : 400 ms, NO DATA
  HOLD --> DRIVE : 400 ms, next pin
  HOLD --> SWEEP : after last pin
  SWEEP --> DRIVE : PASS or FAIL in header
```

A sweep passes when no pin failed. The PASS or FAIL stays on the top line while the next sweep runs. Turning the knob, pressing it, or pressing the port button calls `stopTest()` from any state.

## Evaluate

`evaluate()` looks at two facts about the received string: how many inputs are HIGH, and whether the expected one is.

```mermaid
flowchart TD
  S(["evaluate(mode, reading, slot)"]) --> CNT["ones = count of 1s, hit = reading at slot is 1"]
  CNT --> MODE{"Mode"}
  MODE -- Continuity --> C1{"hit?"}
  C1 -- yes --> R_C["CONNECTED"]
  C1 -- no --> R_CO["NOT CONNECTED, fails"]
  MODE -- Short --> S1{"ones > 1?"}
  S1 -- yes --> R_SS["SHORTED, fails"]
  S1 -- no --> S2{"ones = 0?"}
  S2 -- yes --> R_SO["NOT CONNECTED, does not fail"]
  S2 -- no --> R_SC["CLEAR"]
  MODE -- Wiring --> W1{"ones = 0?"}
  W1 -- yes --> R_WO["NOT CONNECTED, fails"]
  W1 -- no --> W2{"ones > 1?"}
  W2 -- yes --> R_WS["SHORTED, fails"]
  W2 -- no --> W3{"hit?"}
  W3 -- yes --> R_WK["OK"]
  W3 -- no --> R_WX["PIN n -> PIN m, fails"]
```

The slot is the string position (and LED) the driven pin should light. RJ45 uses slots 0–7. RJ11 and BNC use slots 3 and 4, the middle two inputs. If no string arrives in 400 ms the step is `NO DATA`, which fails in every mode.

A crossed wire in Wiring mode looks like this. Pin 8 was driven, but the transmitter saw it on the input for pin 6:

```
WIRING FAIL

SENT: 10000000
RECV: 00100000

PIN 8 -> PIN 6
WIRCLR: Brown
```

## Manual mode

The encoder picks the pin and the radio is read continuously, so the screen tracks the cable live.

```mermaid
flowchart TD
  M0(["runManual(steps)"]) --> M1{"Encoder turned?"}
  M1 -- yes --> M2["Move pin index, drive new pin, update LEDs"]
  M1 -- no --> M3["Drain radio queue, keep newest string"]
  M2 --> M3
  M3 --> M4{"Got a string?"}
  M4 -- "yes, changed" --> M5["Store it, screen out of date"]
  M4 -- "yes, same" --> M8{"Screen out of date?"}
  M4 -- no --> M6{"Nothing for 500 ms?"}
  M6 -- yes --> M7["Show NO DATA RECEIVED"]
  M6 -- no --> M8
  M5 --> M8
  M7 --> M8
  M8 -- yes --> M9["drawManual()"]
```

Manual mode works on all four ports. Pressing the knob returns to the menu and releases every port pin. Pressing the port button switches port and drives that port's first pin.

## Transmitter

The transmitter only reads and reports. It has no idea which pin the receiver is driving.

```mermaid
flowchart TD
  T0(["loop()"]) --> T1{"Button pressed? 50 ms debounce"}
  T1 -- yes --> T2["Next port: NONE, RJ45, RJ11, BNC"]
  T1 -- no --> T3{"50 ms since last sample?"}
  T2 --> T3
  T3 -- no --> TR(["return"])
  T3 -- yes --> T4{"Port is NONE?"}
  T4 -- yes --> T5["LEDs off, send nothing"]
  T4 -- no --> T6["Read inputs on pins 2 to 9"]
  T6 --> T7{"RJ11 or BNC?"}
  T7 -- yes --> T8["Keep slots 3 and 4, zero the rest"]
  T7 -- no --> T9["Show string on 8 LEDs"]
  T8 --> T9
  T9 --> T10["radio.write: 8 chars + NUL"]
  T10 --> T11{"Changed since last log?"}
  T11 -- yes --> T12["Serial.println(string)"]
```

Sending nothing when no port is selected makes the receiver show `NO DATA RECEIVED`. v1 kept sending its last reading, so the receiver acted on stale data.
