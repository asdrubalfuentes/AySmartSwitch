<div align="center">

# AySmartSwitch

**Secure firmware for AYSAFI's IoT instruments: relays, inputs, sensors and alarms, managed 100% from the cloud.**

![ESP32](https://img.shields.io/badge/ESP32-WROOM--32%20%C2%B7%20C3-E7352C?logo=espressif&logoColor=white) [![PlatformIO](https://img.shields.io/badge/PlatformIO-Arduino-F5822A?logo=platformio&logoColor=white)](https://platformio.org) ![MQTT](https://img.shields.io/badge/MQTT-TLS-660066?logo=mqtt&logoColor=white) ![OTA](https://img.shields.io/badge/OTA-ECDSA%20P--256-2E7D32) [![Release](https://img.shields.io/github/v/release/asdrubalfuentes/AySmartSwitch?label=release)](https://github.com/asdrubalfuentes/AySmartSwitch/releases/latest) [![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/asdrubalfuentes/AySmartSwitch/blob/HEAD/LICENSE)

[🇪🇸 Español](README.md) · 🇬🇧 **English**

</div>

<p align="center"><img src="docs/esquema-puerta-esp32c3.svg" alt="ESP32-C3 SuperMini door/gate wiring" width="760"></p>

## ✨ Highlights

- **Zero compiled-in configuration:** the device enrols with a **one-time code** and receives its MQTT credentials and channel configuration over HTTPS.
- **Signed OTA:** every firmware is verified with **SHA-256 + an ECDSA P-256 signature** before it is installed; no valid signature, no install.
- **End-to-end security:** HTTPS and MQTT/TLS validated against Let's Encrypt roots, per-device MQTT username and password, and per-device topic ACLs.
- **Built for the field:** relays always boot de-energised and pulses are cut by a hardware timer; captive portal, status LED and a diagnostic console.
- **Two platforms:** ESP32-WROOM-32 and ESP32-C3 SuperMini (with a complete guide for door and gate openers).

---

## 📘 Technical documentation

Firmware for AYSAFI's connected instruments: relays (gates, doors, loads), digital inputs
(contacts, PIR), temperature/humidity (DHT11/22) and analog readings, with configurable alarms.
It is managed from the **aySmartSwitch** app (`monitor-api`): the device carries no compiled-in
configuration; everything is delivered by the server when the device enrols.

| Board | PlatformIO environment | Release files |
|---|---|---|
| ESP32-WROOM-32 | `esp32dev` | `firmware-esp32.{bin,sha256,sig}` |
| ESP32-C3 SuperMini | `c3mini` | `firmware-esp32c3.{bin,sha256,sig}` |

**ESP32-C3 SuperMini for door and gate openers:** wiring diagram, pins, tests and commissioning in
[`docs/ESP32-C3-SuperMini.en.md`](docs/ESP32-C3-SuperMini.en.md). Every unit has a diagnostic console on the
serial port (type `ayuda`).

> The previous version (ESP8266/ESP32 with credentials in the code) is kept on the [`v1-legacy`](https://github.com/asdrubalfuentes/AySmartSwitch/tree/v1-legacy) branch.

## First time (new unit)

1. Flash over USB once: `pio run -e c3mini -t upload` (C3 SuperMini) or `pio run -e esp32dev -t upload` (WROOM).
2. In the app, the administrator creates the instrument (from a template or with its functions and pins)
   and presses **Enrol device**: an **`ABCD-EFGH` code** is generated (single use, expires in 24 h).
3. Power the unit on and connect from a phone to its **`AySmartSwitch-XXXX`** network
   (password = last 8 digits of its MAC, printed on the label). The captive portal opens
   (or `http://192.168.4.1`): pick the site WiFi, type its password and the code.
4. The unit reboots, connects, redeems the code over HTTPS and receives its MQTT credentials and
   channel configuration. From then on it shows up as **online** in the app.

**BOOT button (GPIO0 on WROOM, GPIO9 on C3):** 3 s = open the portal · 10 s = factory reset.
LED: fast blink = portal open · slow = no WiFi · very slow = no server · off = all good.

## Pins (ESP32-WROOM-32)

The app only allows safe pins to be assigned: outputs 4, 5, 13, 14, 16–19, 21–23, 25–27, 32, 33; inputs those
plus 34, 35, 36, 39 (input only, no pull-up); analog on ADC1 (32–36, 39). Pins 0, 2, 12, 15 and 6–11 are avoided.
Relays always boot de-energised, and the end of a pulse is cut by a hardware timer,
independent of the main program.

## MQTT protocol (`aysafi/<org>/<deviceId>/…`)

| Topic | Direction | Content |
|---|---|---|
| `status` (retained, LWT) | device → | `{online, fw, ip, rssi, uptime_s, cfgv}`; the LWT publishes `{online:false}` |
| `metrics` | device → | `{fw, uptime_s, rssi, heap_free, heap_min, reset_reason, wifi_reconnects, mqtt_reconnects, ciclos}` |
| `ch/<id>/state` (retained) | device → | `{v}` (`on`/`off`, `activo`/`inactivo`, or the measured value) |
| `ch/<id>/evt` | device → | `{evt:'alarma'\|'normal', nombre, cond, valor}` |
| `ch/<id>/ack` | device → | `{id, ok, detail}` |
| `ch/<id>/cmd` | → device | `{id, v:'pulso'\|'on'\|'off', by, exp}`; if `exp` has already passed, it is not executed |
| `cfg` (retained) | → device | `{cfgv}`: there is a new configuration, the device fetches it over HTTPS |

`<id>` is the function id on the server. The `deviceId` is the 12 hex digits of the MAC.

## Updates (OTA)

Every 6 h (and from the portal) the device checks the repository's `releases/latest/download/version.txt`;
if there is a newer version it downloads `firmware-<board>.bin`, verifies its **SHA-256** and its **ECDSA P-256 signature**
(`firmware-<board>.sig`) with the public key in `src/certs.h`, and only then installs it. Without a valid signature it is not installed.

Publishing a release: push a `vX.Y.Z` tag on `main`; the workflow builds, signs and publishes the release.
It requires the **`FW_SIGN_KEY`** repository secret (PEM private key; its fingerprint must match the one in `src/certs.h`).
Keep a copy of that key outside the repository: if it is lost, units have to be re-flashed over USB with a new key.

## Security

- HTTPS and MQTT/TLS validate the certificate against the Let's Encrypt roots: ISRG Root X1, Root YR and Root YE (`src/certs.h`).
- Each device has its own MQTT username and password; the password is stored only on the device and as a hash on the server.
- The server already includes the `/api/mqtt/auth` and `/api/mqtt/acl` hooks to lock down the EMQX broker
  (each device can only publish and subscribe within its own topic tree).

---

## 👤 Author

**Asdrúbal José Fuentes** — founder of **[AYSAFI · Engineering & Technology](https://aysafi.com)**, Coquimbo, Chile.

End-to-end engineering: electronic design, embedded firmware, industrial communications (Modbus, LoRa, MQTT) and web software for automation, telemetry and IoT. Technology built outside the big capital cities, with a focus on efficient and sustainable solutions.

📧 [asdrubal@aysafi.com](mailto:asdrubal@aysafi.com) · 🌐 [aysafi.com](https://aysafi.com) · 🗂️ [More projects](https://github.com/asdrubalfuentes)

> Need something similar for your plant, building or project? Get in touch.

<p align="center"><a href="https://aysafi.com"><img src="https://raw.githubusercontent.com/asdrubalfuentes/miHMI/main/assets/logos/src/LOGO%20AYSAFI%20-%20Horizontal.svg" alt="AYSAFI · Ingeniería y Tecnología" width="220"></a></p>
