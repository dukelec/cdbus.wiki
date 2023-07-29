# List of CDBUS‐related ASIC chips

## CDCTL01A

The CDCTL01A is a SPI-to-UART controller based on the CDBUS IP core, with the UART port fixed to use the CDBUS protocol.

Features:
 - 50Mbps maximum UART baudrate.
 - 50MHz maximum SPI clock.
 - Small package: QFN16 3x3mm.
 - 3.3V (±10%) single power supply.
 - Operating teperature range: -40 ~ 125 °C.
 - Crystal oscillator or external clock input.
 - 4-wire or 3-wire SPI (SDO and SDI connect together).
 - 5V tolerant RI input.

Reference Schematic:  
<img alt="cdctl01a_sch" src="https://github.com/dukelec/cdbus/assets/4454365/33b63903-3f18-42ce-bec1-1169acf6115e" width="440px">

<img alt="bridge_asic" src="https://github.com/dukelec/cdbus/assets/4454365/28ecb319-6a4c-45ab-8110-24ef81ac80bb" width="600px">

Datasheet: https://dukelec.com/en/download.html


## X1600

Low-Power AIoT Microprocessor

Features:
 - 50Mbps maximum CDBUS baudrate.
 - XBurst1 CPU at 1.0GHz.
 - Ultra-Low Power Consumption.
 - LPDDR2 in Package (X1600: 32MBytes, X1600E: 64MBytes).
 - Secondary XBurst0 for Security and Real-time Control.
 - Package BGA-159, 9mm x 9mm x 1.38mm, 0.65mm Pitch.
 - Embedded Linux is supported by default.

![x1600_block](https://github.com/dukelec/cdbus/assets/4454365/9d49da14-a394-425b-adaf-4373a9c5c06d)

![x1600](https://github.com/dukelec/cdbus/assets/4454365/494730f6-742b-4900-b24a-956f40cca855)

Website: http://www.ingenic.com