# Dell OptiPlex 5080 Fan Tachometer Spoof (RP2040-Zero)

## Main Issue

On the Dell OptiPlex 5080, the BIOS provides no toggle or setting to disable fan-speed monitoring for a secondary/rear fan. When the second fan is disconnected, unplugged, or replaced with a non-reporting/modified setup, the motherboard reads 0 RPM on the tachometer sense line, triggers a Rear Fan Failure POST error, and halts or blocks normal boot until addressed.

Because the firmware check cannot be turned off in BIOS, emulating a steady ~60 Hz open-collector pulse (~1,800 RPM at 2 pulses/rev) on the sense pin satisfies the POST check without needing the physical fan's tachometer signal.

Spoof the **Rear Fan Failure** POST error on a **Dell OptiPlex 5080** using a **Waveshare RP2040-Zero** and a **BC337-25** NPN transistor configured as an open-drain tachometer emulator (~60 Hz / ~1,800 RPM at 2 pulses per revolution).

## Installed Hardware

![Installed RP2040-Zero tachometer spoof board inside Dell OptiPlex 5080 chassis](IMG_1452.jpg)
![Diagram tachometer spoof board inside Dell OptiPlex 5080 chassis](diagram.jpeg)

## Bill of Materials

* **MCU:** RP2040-Zero (USB-C)
* **Transistor:** BC337-25 NPN (open-drain / open-collector sink for the sense line; verify C/B/E pinout with a multimeter/datasheet before soldering)
* **Base Resistor:** 1 kΩ (between `GP0` and transistor Base)
* **Perfboard & Zip Tie:** For secure mounting inside the chassis
* **Power:** External 5V / USB source (do **not** power the RP2040-Zero from the 12V fan rail)

## Wiring & Pinout

| Signal / Connection | Source | Destination | Notes |
| :--- | :--- | :--- | :--- |
| Tach Pulse | RP2040-Zero `GP0` | 1 kΩ resistor → BC337-25 Base | 3.3V logic drives open-drain stage |
| Sense / Tach | BC337-25 Collector | Dell 4-pin header Pin 3 (Yellow) | Sinks Dell's pull-up at 60 Hz |
| Common Ground | RP2040-Zero `GND` | BC337-25 Emitter + Dell Pin 1 (Black) | Must share common ground |
| +12V Rail | Dell Pin 2 (Red) | Unconnected (`NC`) | Do not connect to RP2040-Zero |
| PWM | Dell Pin 4 (Blue) | Unconnected (`NC`) | Verify BIOS behavior for your harness |
| Onboard LED | RP2040-Zero `GP16` | Unused in final firmware | WS2812 RGB omitted for minimal/LED-free build |

> **Safety Check:** Always verify TO-92 pinouts before soldering. If a component tester fails to read a transistor, test junctions in diode mode or swap in a known-good NPN/logic-level N-MOSFET.

## Setup & Flashing (Windows 10 + Arduino-Pico)

1. Open **Arduino IDE** → **File** → **Preferences** and add the Arduino-Pico boards manager URL:

   ```text
   https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json
   ```
2. Open **Tools** → **Board** → **Boards Manager**, search `pico`, and install **Raspberry Pi Pico/RP2040/RP2350** by Earle F. Philhower, III.
3. Select **Tools** → **Board** → **Waveshare RP2040 Zero**.
4. Put the board into BOOTSEL mode (`RPI-RP2` drive) if needed, pick the target port/UF2 board, and click **Upload**.

## Firmware (60 Hz Hardware-Timer Tach, No LED)

```cpp
#include <Arduino.h>
#include <pico/time.h>

constexpr uint8_t TACH_PIN = 0;               // GP0 -> 1k -> Base/Gate (open-drain to Tach)
constexpr uint32_t TACH_HZ = 60;              // 60 Hz = 1800 RPM at 2 pulses/rev
constexpr int64_t HALF_PERIOD_US = 1000000LL / (TACH_HZ * 2); // 8333 us

volatile bool tach_state = false;
repeating_timer_t tach_timer;

bool tach_timer_cb(repeating_timer_t *rt) {
  (void)rt;
  tach_state = !tach_state;
  digitalWrite(TACH_PIN, tach_state ? HIGH : LOW);
  return true;
}

void setup() {
  pinMode(TACH_PIN, OUTPUT);
  digitalWrite(TACH_PIN, LOW);
  add_repeating_timer_us(-HALF_PERIOD_US, tach_timer_cb, nullptr, &tach_timer);
}

void loop() {
  tight_loop_contents();
}
```

## Troubleshooting

* **POST error still appears:** Confirm `GND` is shared between the RP2040-Zero, transistor emitter, and Dell Pin 1 (Black), and verify `GP0` is actually toggling at ~60 Hz.
* **No LED blink:** Expected in the final firmware—LED control is intentionally omitted, and some RP2040-Zero clones/revisions also leave the WS2812 unlit.
* **Mounting clearance:** Keep exposed solder joints and leads insulated from the metal chassis and drive cage.

## Verification & Disclaimer

* Verify ~60 Hz on the collector/sense output before connecting to the motherboard.
* Provided as-is; double-check thermal airflow inside your OptiPlex 5080 before disabling or replacing physical fans.

## License

[MIT](LICENSE). You may use, change and share this project, also in commercial work, if you keep the copyright notice. There is no warranty.
