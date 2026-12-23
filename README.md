# STM32 Bare-Metal Project (SKEE3223 Microprocessors)

Register-level (CMSIS) programming on the **Nucleo-F446RE (STM32F446RE)**, with no HAL and no Arduino libraries. The end goal is a small moisture monitor with hysteresis pump control, built one peripheral at a time.

## Team

| Name | Matric No. | GitHub |
|------|------------|--------|
| MUHAMMAD ADIB ZAKWAN BIN MOHD ZAMRI | A25KE0281 | @AdibZak567 |

## Hardware and tools

- Board: Nucleo-F446RE (ARM Cortex-M4, 16 MHz HSI clock)
- IDE: Keil µVision (ARM Compiler 6), STM32F4xx_DFP 2.17.1
- Serial: ST-LINK virtual COM port, 9600 baud, 8N1

## Milestones

| # | Focus | Type | Due | Status |
|---|-------|------|-----|--------|
| 1 | GPIO output, PA5 blinky | Individual | 24 Dec 2026 | Done / In progress |
| 2 | Button input (PC13) and USART2 telemetry | Group | 31 Dec 2026 | In progress |
| 3 | ADC1 (PA0) and serial output | Group | 7 Jan 2027 | Not started |
| 4 | SysTick, EXTI13, UART RX interrupt, LED bar graph | Group | 14 Jan 2027 | Not started |
| 5 | Full integration and hysteresis pump control | Group | 21 Jan 2027 | Not started |

## Repository layout

```
Milestone_2/   Button input and USART2 telemetry
Milestone_3/   (coming soon)
...
```

## Milestone 2: what it does

- Reads user button B1 (PC13) with the internal pull-up, so a press reads 0.
- Sends text over USART2 (PA2/PA3, AF7) at 9600 baud. BRR = `0x0683`.
- Prints one `EVENT` line per button press.

## How to build

1. Open the `.uvprojx` file in Keil µVision.
2. Select device STM32F446RETx, and pin the pack to STM32F4xx_DFP 2.17.1.

## Milestone 1 (MS1)
- **Demo Video:** (https://youtube.com/shorts/ci-WMSr-fmw)
- **Files:** `main.c`, `Blinky Project.uvprojx`
4. Build with F7, flash with F8, and open the ST-LINK virtual COM port at 9600 8N1.

## Notes

- Build output (`Objects/`, `Listings/`) is not committed.
