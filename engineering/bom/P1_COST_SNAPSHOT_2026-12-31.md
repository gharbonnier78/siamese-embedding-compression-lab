# P1 / P1B prototype — indicative component budget (31 December 2026)

**Quote snapshot**, not an order authorization. Based on the existing `P1_PROCUREMENT_CANDIDATES_2026-11-20.csv` (which includes P1A base and P1B additions). Retail web listings were checked on 2026-12-31. Prices below generally appear consumer VAT-inclusive at each seller's own country rate; cross-border Belgian/other VAT, shipping, availability and payment totals are not confirmed.

## P1A base (first open benchtop)

| BOM ID | Exact candidate | Quantity | Unit EUR displayed | Total EUR | Vendor quote/source | status |
|---|---|---:|---:|---:|---|---|
| P1-001 | Radxa ROCK 5B 8GB RS119-D8P1 | 1 | 201.11 | 201.11 | https://www.innet24.de/makerspace/single-board-computer/rock-piradxa/rock-5b/ | SKU and stock must be checked |
| P1-002 | Radxa Power PD30W EU AP002 | 1 | 23.91 | 23.91 | https://www.computerg.shop/fr/shop/21498570-zbh-power-supply-ap002-radxa-power-pd-30w-eu-raspberry-5-kompatibel-83990 | consumer price; verify final cart |
| P1-003 | ROCK 5B fan/heatsink RDX-FAN-4012-WHITE | 1 | 8.14 | 8.14 | https://www.innet24.de/makerspace/single-board-computer/rock-piradxa/rock-5b/ | P1 bench only |
| P1-004 | SanDisk High Endurance microSD 128GB SDSQQNR-128G-GN6IA | 1 | 44.50 | 44.50 | https://www.bol.com/nl/nl/p/sandisk-high-endurance-geheugenkaart-128gb/9200000109510943/ | storage choice tentative |
| P1-005 | Arducam B0385 OV9782 color USB global-shutter | 1 | 68.90 | 68.90 | https://www.welectron.com/Arducam-B0385-120fps-Global-Shutter-Color-USB-Camera-Board_1 | listed long lead time; trigger unverified |
| P1-007 | Raspberry Pi Pico 2 | 1 | 6.00 | 6.00 | https://chatgpt.com/?hints=search&q=Raspberry+Pi+Pico+2 | Kubii offer, verify checkout |
| P1-008 | Adafruit 5832 INA228 power monitor | 2 | 15.756 | 31.51 | https://www.digikey.fr/fr/products/detail/adafruit-industries-llc/5832/21839815 | DigiKey price includes French VAT |
| P1-009 | Adafruit 5665 SHT45 humidity/temp breakout | 1 | 13.32 | 13.32 | https://www.digikey.fr/fr/products/detail/adafruit-industries-llc/5665/17831054 | DigiKey price includes French VAT |
| P1-011 | I2C/Qwiic/JST GPIO cable assortment | 1 set | not quoted | **15.00 assumed** | TBD | estimation, not retailer quote |
| P1-012 | Two Cat6 Ethernet cables | 2 | not quoted | **10.00 assumed** | TBD | estimation |
| P1-015 | 3D printed open fixture/dry-fit | 1 | not quoted | **30.00 assumed** | own/fab service | estimation |

**Quoted-line P1A subtotal ~397.39 EUR; assumed simple accessories/printed fixture 55 EUR; indicative P1A total ~452.39 EUR.** Existing PC is reused, external calibrated DC power analyser **borrowed/lab/rented**, not purchased. Excludes freight, seller VAT recalculation, customs/import, instruments, paid labour and lost component replacements. A no-camera hardware mock costs less but cannot test capture.

## P1B additions: RGB/NIR, PIR, LoRa

| BOM ID | Exact candidate | Quantity | Unit/total EUR | Source | Status |
|---|---|---:|---:|---|---|
| P1-006 | Arducam B0332 OV9281 mono USB global shutter | 1 | 56.90 | https://www.welectron.com/Arducam-B0332-120fps-Global-Shutter-USB-Camera-Board_1 | verify NIR optics and cross-camera sync |
| P1-010 | Panasonic EKMB1301111K PIR | 1 | 25.152 | https://www.digikey.fr/fr/products/detail/panasonic-industry/EKMB1301111K/3046807 | DigiKey French VAT |
| P1-013 | RAK3172-E EU868 evaluation board | 1 | 29.70 | https://soyter.pl/en/menu/evaluation-boards-729.html | price depends on availability; RF approval |
| P1-014 | LoRaWAN gateway / local server | 1 | NOT QUOTED | TBD | **not included** |
| P1-016 | Eye-safe qualified NIR illuminator/driver | 1 | NOT QUOTED | TBD | **do not order before optical safety review** |
| P1-019 | Calibrated thermocouple logger | access/rental | NOT QUOTED | TBD | **not included** |

**P1B quoted additions ~111.75 EUR; combined P1A + P1B ~564.14 EUR** assuming the three additions and 55 EUR basic fixture/accessories; **excluding** actual RF gateway, NIR emitter, measurement instruments and freight. A useful budget envelope with small shipping/misc contingency is **600–700 EUR** for the *COTS dual-camera core*, not a waterproof independent complete product or qualified lab bench.

## Distinct future cost buckets — NOT in P1A/P1B

- Independent precision DC metrology/thermocouples (lab access or instrument rental); climate/optics test access.
- PoE PD/UPS/hot-swap power, batteries, Li-ion safety reviews, NIR illumination, RF receiver/gateway.
- Native KiCad fully designed and reviewed PCB, assembly, small batch, electrical safety/EMC and production firmware.
- Actual waterproof enclosure/optical windows/seals/radio antenna, real mechanical STEP model and qualification.
- Software engineering, lawful data rights, cybersecurity/KMS, operator administration, validation and manufacturing.

**Procurement gate:** verify exact ROCK 5B vs 5B+ (different price and accessory assumptions), camera board revision / trigger, UVC compatibility on selected Linux/SoM, delivery timelines, memory requirements and instrument calibration before submitting any paid order. No clinical/biometric safety/legal product claims arise from this BOM.

Existing source: engineering/bom/P1_PROCUREMENT_CANDIDATES_2026-11-20.csv.
