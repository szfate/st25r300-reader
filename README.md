# ST25R300-reader — NFC Reader Board

A 13.56 MHz NFC reader with its antenna on one 40 x 40 mm board, controlled over SPI. The module is a complete NFC front end built around the STMicroelectronics ST25R300: reader IC, crystal, matching network and a 4-turn center-tapped PCB antenna. It needs no external RF parts and reads tags at 4+ cm, including hard-to-read shapes such as rings.

**Datasheet:** [ST25R300-reader-r2-datasheet.pdf](docs/ST25R300-reader-r2-datasheet.pdf) (preliminary, Rev A, December 2026)

> **Preliminary.** Board r2 has not been tested yet. Values marked *r1* below were measured on board r1, the internal prototype; r2 is expected to match.

![ST25R300 reader r2 board render](images/ST25R300-reader-r2-render.png)

## Features

- STMicroelectronics ST25R300 NFC reader IC
- Reads NFC-A, NFC-B, NFC-F (FeliCa) and NFC-V tags and cards
- NFC-A and NFC-F card emulation
- On-board 4-turn antenna with its matching network
- 4+ cm read range (r1), including hard-to-read tag shapes such as rings
- Low-power card detection to wake the host
- SPI up to 10 Mbit/s, with interrupt and reset lines
- Separate I/O supply: works with 1.8 V, 3.3 V and 5 V hosts
- Supplied with a 20 cm cable to 2.54 mm female headers
- Open hardware (CERN-OHL-W-2.0)

## The ST25R300 Chip

The ST25R300 is STMicroelectronics' high-performance NFC reader IC. The values below are for the IC itself; see [Board Specifications](#board-specifications) for the limits of this board.

- Manufacturer: STMicroelectronics
- Part: ST25R300-AQET
- Package: 32-pin UFQFPN-EP
- Datasheet/product page: https://www.st.com/en/nfc/st25r300.html (datasheet DS14655)
- Host interface: SPI
- Carrier frequency: 13.56 MHz, from a 27.12 MHz crystal
- Supply range: 2.7 to 6.0 V (VDD); 1.65 to 5.5 V (VDD_IO)
- Operating temperature: -40°C to +105°C
- RF output power: up to 2.2 W according to ST. This board does not reach that as supplied (see below)
- Compliant with the EMVCo PCD 3.2a analog and digital requirements. This does not extend to the board

Supported protocols:

| Technology | Standard | Reader, up to | Card emulation |
|---|---|---|---|
| NFC-A | ISO/IEC 14443A | 848 kbit/s | 106 kbit/s |
| NFC-B | ISO/IEC 14443B | 848 kbit/s | – |
| NFC-F | FeliCa | 424 kbit/s | 212 and 424 kbit/s |
| NFC-V | ISO/IEC 15693 | 212 kbit/s | – |

## Board Specifications

| Spec | Value |
|---|---|
| Supply voltage, VTX | 5 V (IC limits: 2.7–6.0 V) |
| I/O supply voltage, VIO | 1.65–5.5 V, must not exceed VTX |
| Supply current, RF field on (r1) | ~250 mA at 5 V |
| Total input power, RF field on (r1) | ~1.25 W at 5 V; the RF output is lower |
| Read range (r1) | 4 cm or more, depending on the tag and nearby metal |
| Ambient temperature | -40°C to +85°C (limited by the X5R capacitors; not characterized over temperature) |
| Antenna | On-board PCB antenna, 4 turns, center tap to GND, 38.8 x 38.8 mm |
| Matching impedance | 15 Ω |
| Host interface | SPI mode 1, up to 10 MHz (5 MHz with VIO below 2.7 V) |
| Dimensions | 40 x 40 mm |

The matching capacitors can be changed to draw more power. Stay below the IC's 500 mA driver limit, and expect the damping resistors to run hotter.

See the [datasheet](docs/ST25R300-reader-r2-datasheet.pdf) for absolute maximum ratings, electrical characteristics, SPI timing and the RF front end.

## Pinout

Connector: Molex PicoBlade 53261-0971, 1x9, 1.25mm pitch (`Conn_01x09`)

| Pin | Signal | Type | Description |
|---|---|---|---|
| 1 | CS | Input | SPI chip select (active low) |
| 2 | MOSI | Input | SPI master out / slave in |
| 3 | SCLK | Input | SPI clock |
| 4 | MISO | Output | SPI master in / slave out (high impedance when the IC has no data to send) |
| 5 | RST | Input | Reset, active high (optional — pulled low on the board, can be left open) |
| 6 | IRQ | Output | Interrupt, active high |
| 7 | VTX | Power | Main and antenna driver supply (5 V) |
| 8 | VIO | Power | Logic supply for pins 1 to 6 (host-provided, 1.65–5.5 V, not above VTX) |
| 9 | GND | Power | Ground |

Signal directions in the table above are from the module's perspective: host → board for inputs, board → host for outputs.

## Connector

On-board connector J1: Molex PicoBlade 53261-0971, 1x9, 1.25 mm pitch, right angle. It mates with housing 51021-0900 and crimp terminals of the 50058 or 50079 series.

The kit (part number **M-ST25R300**) includes a 20 cm cable from J1 to 2.54 mm female headers, which fit the pin headers of common host boards. The pin names are also printed on the back of the board.

## Mechanical

| Spec | Value |
|---|---|
| Board dimensions | 40 x 40 mm, corner radius 5 mm |
| Mounting holes | 4x M3 (3.2 mm, not plated) on a 25 x 25 mm grid |
| Board thickness | 1.2 mm |
| Height above the board | 3.4 mm (J1); other parts 0.8 mm. All parts are on the top side |
| Layer count | 4 |

Placing the module:

- Keep metal away from the antenna: screws, connectors, batteries, displays and metal housings detune it and shorten the read range.
- Mount the board with nylon screws and spacers. The holes are only 0.9 mm from the antenna, so the head of a metal screw would cover it.
- Lead the J1 cable straight out over the board edge. Don't run it along the antenna turns.
- Check the read range in the final housing. If it drops, retune the matching network there.

## How to Use

This board is supplied as hardware only — no firmware or host driver is included. Connect it to a microcontroller or single-board computer via the SPI interface and implement (or port) a driver for the ST25R300.

**Power**

- Use a 5 V supply for VTX that can deliver at least 500 mA. If the supply cable is long, add a bulk capacitor between VTX and GND close to J1.
- Connect VIO to the I/O voltage of the host. Keep it at or below VTX at all times: switch VTX on before VIO or together with it, and off after it.

**SPI**

- Mode 1 (CPOL = 0, CPHA = 1), 8 bits, most significant bit first.
- Keep the wires short. The board has no series resistors; if the signals ring, add them at the host.

**First start**

1. Apply VTX and VIO. If RST is connected, hold it high for at least 10 µs, then low.
2. Wait 1 ms, then read the IC identity register (`3Fh`) to check the SPI connection.
3. Set `gpio_en` = 0 (register `07h`) and `gpio_rw` = 3 (register `08h`). This connects C15 and C18, which are part of this board's EMI filter in reader mode. Switch them off in card emulation, or the matching is wrong.
4. Set `en` in the operation register (`00h`) and wait for the oscillator interrupt.
5. Set `vdddr_en`, wait at least 10 µs, then set `tx_en` and `rx_en` to switch the field on.
6. With the field on, send the direct command Adjust regulators (`68h`).
7. Send the direct command Calibrate RC (`EEh`). The IC is then ready for communication.

This is the order of steps only. See section 5.2 of ST's ST25R300 datasheet for the driver, regulator and protocol settings.

Useful starting points:

- ST’s [ST25R300 product page](https://www.st.com/en/nfc/st25r300.html) — datasheet, application notes, and evaluation firmware
- [JohnMcLear/esphome_st25r](https://github.com/JohnMcLear/esphome_st25r) — third-party ESPHome component for the ST25R300

To build the board yourself, use the Gerbers, parts list and placement file in [production/r2-production](production/r2-production).


## Certifications and Compliance

This board is **not certified** for regulatory or payment-scheme compliance. It is intended for **evaluation, development, and prototyping only**. While the ST25R300 IC is EMVCo PCD 3.2a analog/digital compliant, the assembled board has not undergone EMVCo, FCC, CE, or other required certifications. Do not use it in a production or end-user product without completing the appropriate testing and certification for your jurisdiction and application.

## Warnings

> **Hot surface!** The damping resistors R2 and R3 reach about 80°C in operation (r1), and the board around them warms up over time. Don't touch them during or shortly after use, and keep heat-sensitive parts and thin plastic away from them. Switch the field off between reads to lower the temperature.
>
> **No ESD protection.** The board adds no ESD protection at J1.


## Board Revisions

| Board | Date | Changes |
|---|---|---|
| r2 | December 2026 | First released version. Matching network, EMI filter and damping resistors set from tests on r1. Driver supply and AGD capacitors changed. Firefly logo and repository address added to the markings |
| r1 | April 2026 | Internal prototype, used for testing and tuning. Not sold or supplied |

## Known Issues / Next Revision (R3) TODO

Nothing yet...


## License

Hardware design files in this repository are licensed under the **CERN Open Hardware Licence Version 2 - Weakly Reciprocal (CERN-OHL-W-2.0)**.

See [LICENSE](LICENSE) for the full license text.