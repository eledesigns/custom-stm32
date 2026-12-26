# Custom STM32 Development Board

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Made with KiCad](https://img.shields.io/badge/Made%20with-KiCad-blue.svg)](https://www.kicad.org/)

A compact STM32F103C8T6 development board with USB, battery and external power inputs, 5 V and 3.3 V regulation, SWD debugging, CAN, and accessible communication interfaces.

Designed and laid out in KiCad.

<p align="center">
  <img src="image/front-view.png" alt="Front view of the custom STM32 board" width="49%">
  <img src="image/back-view.png" alt="Back view of the custom STM32 board" width="49%">
</p>

## Features

- **MCU:** STM32F103C8T6
  - Arm Cortex-M3
  - 72 MHz maximum clock
  - 64 KB flash
  - 20 KB RAM
  - 37 GPIO
- **Power inputs**
  - USB-C 2.0
  - External battery or supply terminal
  - Selectable slide switch
- **Regulation**
  - 5 V rail using LM2574HVM-5
  - 3.3 V rail using LM2574HVM-3.3
- **Interfaces**
  - USB 2.0
  - CAN with TJA1051T high-speed transceiver
  - UART
  - I2C
  - SPI
  - PWM
  - ADC
  - SWD
- **Board conveniences**
  - Reset and BOOT0 controls
  - Debug, USB and battery status LEDs
  - 1.00 mm and 2.54 mm header arrangements
  - Exposed digital, analog and communication pin groups

## Board views

| Front | Back |
| --- | --- |
| ![PCB front](image/front-view.png) | ![PCB back](image/back-view.png) |

| PCB layout | Pinout | STM32 schematic | Power schematic |
| --- | --- | --- | --- |
| <img src="image/pcb.png" alt="PCB layout" width="220"> | <img src="image/pinout.png" alt="Board pinout" width="220"> | <img src="image/stm32.png" alt="STM32 schematic" width="220"> | <img src="image/power.png" alt="Power schematic" width="220"> |

## Pin header overview

The board provides labeled headers for the following peripheral groups:

| Group | Available connections |
| --- | --- |
| Digital | GPIO and digital signal headers |
| Analog | ADC-capable pins |
| PWM | PWM output pins |
| UART | UART1, UART2 and UART3 |
| I2C | I2C1 and I2C2 |
| SPI | SPI1 and SPI2 |
| CAN | CAN H / CAN L with TJA1051T |
| SWD | SWDIO, SWCLK and related debug signals |

Refer to [the pinout sheet](hardware/pinout.kicad_sch) and [pinout image](image/pinout.png) before assigning peripherals. GPIO function availability depends on the STM32F103 pin alternate-function mapping and firmware configuration.

## Power

The board supports USB-C and battery/external supply paths with switching regulation to generate 5 V and 3.3 V rails.

- Use one appropriately rated primary power source at a time.
- Verify input polarity before connecting battery or external supply.
- Confirm jumper, switch and load-circuit settings in the [power schematic](hardware/power.kicad_sch) before energizing.
- The 3.3 V rail is intended for the STM32 and compatible low-voltage peripherals.
- The 5 V rail is intended for 5 V circuitry and is also exposed through board headers.

> [!WARNING]
> This is custom hardware under development. Inspect the schematic and PCB, check input voltage limits, and test the board with a current-limited supply before connecting sensitive peripherals.

## Repository layout

```text
custom-stm32/
├── hardware/
│   ├── stm32.kicad_sch       # MCU and main project sheet
│   ├── pinout.kicad_sch      # Peripheral and pin header sheet
│   ├── power.kicad_sch       # Power input and regulation sheet
│   ├── stm32.kicad_pcb       # PCB layout
│   └── stm32.kicad_pro       # KiCad project
├── image/
│   ├── front-view.png
│   ├── back-view.png
│   ├── pcb.png
│   ├── pinout.png
│   ├── stm32.png
│   └── power.png
└── LICENSE
```

## Opening the project

1. Install [KiCad 10](https://www.kicad.org/download/) or a compatible release.
2. Clone the repository:

   ```bash
   git clone https://github.com/eledesigns/custom-stm32.git
   cd custom-stm32
   ```

3. Open `hardware/stm32.kicad_pro` in KiCad.
4. Use the schematic and PCB editors to inspect, modify or export the design.

## Manufacturing

The complete PCB layout is in `hardware/stm32.kicad_pcb`. Before fabrication:

1. Run **Schematic Editor > Inspect > ERC**.
2. Run **PCB Editor > Inspect > DRC**.
3. Review copper, silkscreen, solder-mask and courtyard clearance.
4. Verify the USB-C connector, terminal block and header footprints.
5. Confirm the BOM values and regulator inductor/capacitor requirements against the schematic.
6. Generate Gerbers and drill files using the manufacturer's fabrication package.

No firmware, bootloader or software toolchain is included in this repository.

## Contributing

Contributions are welcome. Good areas for improvement include firmware support, BOM and assembly documentation, power validation, and manufacturing output.

Please open an issue for hardware changes or pull requests that modify the schematic or layout. Include the KiCad version and a description of the electrical impact.

## License

This project is licensed under the [MIT License](LICENSE).
