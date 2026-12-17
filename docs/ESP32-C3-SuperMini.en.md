# aySmartSwitch with the ESP32-C3 SuperMini — door and gate opening control

> 🇪🇸 Spanish original: [ESP32-C3-SuperMini.md](ESP32-C3-SuperMini.md)

![Wiring diagram](esquema-puerta-esp32c3.svg)

The **ESP32-C3 SuperMini** board (4 MB, WiFi, native USB-C) runs the same v2 firmware as the ESP32-WROOM-32.
It is programmed once over USB; after that it enrols from the app like any other unit and updates
itself over the Internet (signed OTA).

## Bill of materials

| Qty | Item | Note |
|---|---|---|
| 1 | ESP32-C3 SuperMini | |
| 1 | 1-channel 5 V relay module **with optocoupler** | dry contact (COM / NO / NC) |
| 1 | 5 V, 1 A power supply | USB charger or an HLK-PM01 module in a closed enclosure |
| 1 | NO magnetic (reed) sensor | optional: reports whether the gate is closed |
| 1 | 10 kΩ resistor | on the relay's IN input (see below) |
| — | Wire, terminal blocks, plastic enclosure | |
| 1 | DHT22 + 10 kΩ | optional (temperature and humidity) |

## Pins (those the app allows on this board)

| Use | GPIO | Notes |
|---|---|---|
| Relay / outputs | **4** (default), 0, 1, 3, 5, 6, 7, 10 | |
| Inputs (sensor, push button) | **3** (default), 0, 1, 4, 5, 6, 7, 10 | with internal pull-up |
| Analog (0–3.3 V) | 0, 1, 3, 4 | ADC1; ADC2 (GPIO5) does not work with WiFi |
| DHT22 | **10** (default) | |
| **Reserved** | 2, 8, 9, 18, 19, 20, 21 | 2/8/9 are boot pins (8 = LED, 9 = BOOT button); 18/19 = USB; 20/21 = UART0 |

The server rejects any other pin, and refuses to enrol a unit whose board does not match the instrument's.

## Wiring (see the diagram)

1. **Power:** 5 V supply → the board's `5V` and `GND` pins. Do not connect the PC's USB and the 5 V supply at the same time
   (use a single power source).
2. **Relay:** `VCC` → 5 V · `GND` → GND · `IN` → **GPIO4**.
   - A **10 kΩ** resistor between `IN` and **GND** if the module activates on a HIGH level, or between `IN` and **3V3** if it activates
     on a LOW level (most blue modules). It prevents the relay from pulsing at power-up or reset.
3. **Gate:** the relay's `COM` and `NO` terminals go **in parallel with the push button** of the gate controller (the two terminals
   where the button or the remote receiver is already connected). The relay only simulates a button press; the original button keeps working.
4. **State sensor (optional):** one reed terminal → **GPIO3**, the other → **GND**. The magnet goes on the gate leaf
   and the sensor on the frame. Closed contact (magnet nearby) = channel **active**; if your installation is the other way round, tick
   *Inverted logic* on the function.

### 12 V electric lock (instead of a gate controller)

The relay cannot power the lock from the board's 5 V. Use a **separate 12 V supply**:
`+12 V → COM`, `NO → lock (+)`, `lock (−) → supply (−)`. Fit a **1N4007 diode** in parallel with the coil
(cathode, the stripe, towards +) to protect the contact. Check that the relay can handle the lock's current.

> **Safety:** the whole installation is low voltage. Do not connect 220 V to the relay module; for mains motors or locks
> use their controller's push-button input or a certified contactor, inside a closed enclosure.

## Programming the board (once, over USB)

```bash
pio run -e c3mini -t upload --upload-port COMx      # COMx = the port that appears when the board is plugged in
```

The board shows up as a *USB Serial Device (COMx)*. If it does not appear: hold **BOOT** while plugging it in
(download mode) and try again. The serial monitor uses 115,200 baud.

## Testing over the USB cable (diagnostic console)

Open the serial monitor (`pio device monitor -b 115200`) and type `ayuda` (help):

| Command | What it is for |
|---|---|
| `estado` | version, board, device id, WiFi, server, memory |
| `canales` | configured relays and sensors with their state |
| `salida 4 500` | 500 ms test pulse on GPIO4 → the relay should **click** and light its LED |
| `escuchar 3 20` | watches GPIO3 for 20 s and shows every change → move the magnet towards and away from the sensor |
| `led` | blinks the board's blue LED 3 times |
| `wifi` | lists visible WiFi networks |
| `wifi MyNet\|password` | saves the WiFi and reboots (alternative to the phone portal) |
| `codigo ABCD-EFGH` | saves the enrolment code |
| `rele 0 pulso` | actuates channel 0 once enrolled |
| `portal`, `reiniciar`, `fabrica confirmar` | open the portal, reboot, factory reset |

## Registering the unit

1. In the **aySmartSwitch → Instruments → New** app: choose the **ESP32-C3 SuperMini** board, the
   **Gate or door (relay + state sensor)** template and the customer. The pins (relay 4, sensor 3) come pre-filled.
   Adjust the pulse (500 ms is typical) and tick **Active-low module** if your relay turns on with a low level.
2. Press **Enrol device** → an `ABCD-EFGH` code valid for 24 h appears.
3. Power the board. From a phone, connect to the **`AySmartSwitch-XXXX`** network (password = last 8 digits of the MAC, which the
   unit prints on the serial port at boot), choose your WiFi, type its password and the code.
4. Within seconds the instrument shows up **Online** and the dashboard button opens the gate.

## If something does not work

| Symptom | Likely cause |
|---|---|
| The relay works backwards (stays on and releases when pressed) | *Active-low module* is missing on the function |
| The relay clicks at power-up | the 10 kΩ resistor on `IN` is missing |
| The dashboard shows the gate "closed" when it is open | tick *Inverted logic* on the sensor |
| The COM port does not appear | charge-only cable, or download mode (BOOT held while plugging in) |
| Fast LED blink | portal open · slow: no WiFi · very slow: no server |
| "This unit is a …, but the instrument is configured for …" | the board chosen in the app is not the one you are enrolling |

## Confirmation of every command (network effectiveness)

Every command sent from the app is logged with its identifier and travels this path:

1. the server publishes it and records the departure time;
2. the unit receives it, **reads back the relay pin** to check that the chip drove it to the requested level (this detects a
   shorted or damaged pin; it does not prove that the relay contacts closed: that is what the gate sensor is for) and replies;
3. when the pulse ends it reads the pin again and confirms it returned to rest;
4. the server measures the **round trip** (departure → reply) and marks the command as *confirmed*, *no reply* (15 s),
   *rejected*, *expired* or *pin failure*.

In the app, the instrument's **Metrics** show the rate of confirmed commands, the round-trip time (median, mean,
p95 and maximum), pin failures and the latest commands. Over serial, `rele 0 pulso` and `salida 4 500` show the actual pin reading.
