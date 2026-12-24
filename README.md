# FPV – STM32H743 flight controller

<img src="images/v2.webp" alt="STM32H743 flight controller" width="520" />

STM32 flight controller for a first-person-view racing drone. The controller has completed several successful test flights.

**→ [Watch the project video (in Bulgarian)](https://www.instagram.com/p/DZCY3pAxPde/)**

## Specifications

| Feature | Details |
| --- | --- |
| MCU | STM32H743 |
| IMU | SPI IMU (ICM-42688-P accelerometer + gyroscope) |
| Flash memory | I²C 128 MB serial flash memory |
| USB | USB-C connector |
| Regulators | On-board 9 V, 5 V, and 3.3 V regulators |
| PCB | 4-layer 30×30 mm |
| Firmware | Betaflight, ArduPilot, PX4, INAV |
| Target | `AIRBRAINH743` (PX4: `gearup_airbrainh743_default`) |

## Wiring Diagram

<p align="left">
  <img src="images/wiring-top.webp" alt="Top view wiring diagram with pad labels" width="49.5%" />
  <img src="images/wiring-bottom.webp" alt="Bottom view wiring diagram with JST-SH connector pinouts" width="46.5%" />
</p>

## Test Notes

- **Tested** — ADC, UARTs 1–4 and 8, camera, beeper, LED strip, motor outputs 1–4 and debugger.
- **Untested** — current sensing, RX5, RX7 and I²C.
- **Next revision** — LED resistors, buzzer pull-up, USB connector placement and ADC voltage divider.

[Board holder](holder/fc-holder.step) · [PCB routing](images/layout.webp)

## Credits

Built together with [Kaloyan Dimitrov](https://github.com/kaloyankdimitrov).

## License

This project is licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0).

---

*December 2025*
