# STM32 Environmental Monitor with OLED Menu

A bare-metal environmental monitor on the **STM32F407VGT6** (STM32F4 Discovery). It reads **temperature** (NTC thermistor) and **ambient light** (LDR) through the 12-bit ADC, shows them on an **SSD1306 OLED** over I2C, lets the user navigate a small menu with a **rotary encoder** handled by external interrupts, and raises a **buzzer alarm** when the temperature goes above 40 °C.

| Menu | Live reading |
|:---:|:---:|
| ![OLED menu](docs/menu.jpg) | ![OLED light reading](docs/readout.jpg) |

## Features

- **Two analog sensors** on ADC1: LDR on `PA0`, 10 kOhm NTC on `PA1`.
- **Temperature in degrees Celsius** computed from the ADC value with the **Beta-parameter equation** (B = 3950 K, R0 = 10 kOhm at 25 °C, 10 kOhm fixed resistor).
- **OLED user interface** (SSD1306, I2C1 at 100 kHz) with a main menu and two detail screens.
- **Rotary encoder navigation** using EXTI interrupts on `PD4` and `PD5`, direction read from `PD6`, with a software debounce of 200 ms.
- **Three status LEDs** that show which of three light bands the room is in.
- **Buzzer alarm** on `PD7` when the temperature is above 40 °C.

## Hardware

![Sensors and outputs](docs/sensors_outputs.jpg)
*LDR module, NTC thermistor, three status LEDs and buzzer on the breadboard.*

| Function | Part | Pin |
|---|---|---|
| Light sensor | LDR | `PA0` (ADC1_IN0) |
| Temperature sensor | 10 kOhm NTC thermistor | `PA1` (ADC1_IN1) |
| Encoder button | Rotary encoder switch | `PD4` (EXTI, rising edge) |
| Encoder rotation | Rotary encoder A / B | `PD5` (EXTI, rising edge), `PD6` (direction) |
| Display | SSD1306 0.96" OLED | `PB6` (I2C1 SCL), `PB7` (I2C1 SDA) |
| Light level LEDs | 3 LEDs | `PD0`, `PD1`, `PD2` |
| Alarm | Buzzer | `PD7` |

## How it works

**Measurement.** The main loop switches the single ADC between the two channels, performs a polled conversion on each, and refreshes the screen every 100 ms. The LDR reading is inverted in software (`4095 - raw`) so that a higher value means more light.

**Temperature.** The NTC resistance is derived from the divider voltage, then converted to temperature:

```
R_ntc = R_fixed * (3.3 - V) / V
1/T   = 1/T0 + (1/B) * ln(R_ntc / R0)
```

The raw ADC value is clamped to 10-4085 so the logarithm and the division never see a degenerate input.

**Light bands and LEDs.** The three LEDs indicate which band the inverted LDR reading falls in:

| LDR reading (0-4095) | LED |
|---|---|
| below 500 | `PD0` |
| 500 to 1000 | `PD2` |
| above 1000 | `PD1` |

**Screens.**

| Screen | Content |
|---|---|
| Main menu | `Sicaklik` (temperature) and `Isik` (light), `>` marks the selected line |
| Temperature | Temperature in degrees Celsius with the raw ADC value, status `NORMAL`, `ORTA` (above 30 °C) or `KRITIK` (above 40 °C) |
| Light | Light level in percent, status `AZ` (up to 40 %), `NORMAL` (above 40 %) or `COK` (above 80 %) |

**Encoder.** Turning the encoder triggers the `PD5` interrupt, and the state of `PD6` at that moment decides whether the selection moves up or down. Pressing the button (`PD4`) opens the selected screen, and pressing it again returns to the menu. Both interrupt handlers ignore edges that arrive less than 200 ms after the previous one.

## Build and run

1. Open the project in **STM32CubeIDE** (`.project` / `.ioc`).
2. The firmware uses a small SSD1306 driver (`ssd1306.c/.h`, `fonts.c/.h`) located next to `main.c` in the project.
3. Build and flash to the STM32F4 Discovery over its on-board ST-LINK.
4. Wire the sensors, encoder, OLED, LEDs and buzzer as listed in the pin table.

## Possible improvements

- Read both ADC channels with scan mode and DMA instead of polling.
- Replace the fixed 200 ms debounce with a timer-based debounce so fast encoder turns are not missed.
- Add a hysteresis band around the 40 °C alarm threshold to avoid buzzer chatter.

## Author

**Hasan Arda Yaman**, Electrical-Electronics Engineering student at Manisa Celal Bayar University.
[GitHub](https://github.com/ardayaman12) · [LinkedIn](https://linkedin.com/in/hasan-arda-yaman-739910333)
