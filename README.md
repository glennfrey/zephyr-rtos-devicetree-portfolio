# Zephyr RTOS, DeviceTree and Board Bring-Up Portfolio

Glenn Frey Olamit's personal, course-based Zephyr RTOS project portfolio, **built on top of FastBit's Mastering Zephyr RTOS with DeviceTree and Board Bring Up Udemy course** and its upstream source repository.

> **Portfolio notice:** This README replaces the upstream root README for portfolio presentation. The original upstream README is preserved at [`docs/UPSTREAM_README.md`](docs/UPSTREAM_README.md). Upstream source attribution and the Apache-2.0 license are retained.

## Course and source foundation

- **Course:** [Mastering Zephyr RTOS with DeviceTree and Board Bring Up](https://www.udemy.com/course/mastering-zephyr-rtos-with-devicetree/)
- **Instructors shown on the completion certificate:** FastBit Embedded Brain Academy, Fastbit Embedded Technologies, and Kiran Nayak.
- **Upstream source:** [niekiran/mastering-zephyr](https://github.com/niekiran/mastering-zephyr)
- **Upstream commit used:** `591e398b90159d6d0aa50d24d84aff6b7c4612a8`
- **License:** Apache License 2.0; see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

The course and upstream repository provide the technical foundation. This package presents Glenn's course-based learning portfolio; it does not claim that unchanged upstream source is independently original work.

## Project coverage

The retained source contains three course applications and a reusable Zephyr workspace:

| Application or module | Technical coverage | Current evidence |
|---|---|---|
| `001_za_led_blinky/` | Zephyr application structure, GPIO, Devicetree aliases/properties, board overlays, LED control and kernel sleep | Upstream application source retained |
| `002_za_threads_workq_ledburst/` | Button events, message queues, a dedicated thread, delayable work, spinlocks and LED-burst state handling | Upstream application source retained |
| `003_za_tilt_brick_breaker/` | Tilt input, display integration, event-driven game logic, rendering and frame timing | Upstream application source retained |
| `boards/vendor/fastbit_stm32nano/` | Custom STM32F303xC board definition, GPIO LEDs/button, USART1, I2C1 and MPU6050 Devicetree nodes | Upstream board source retained |
| `drivers/`, `dts/bindings/` | Out-of-tree blink and example-sensor drivers with custom Devicetree bindings | Upstream workspace source retained |
| `lib/custom/`, `tests/lib/custom/` | Shared custom library and Zephyr Ztest example | Upstream workspace source retained |
| `app/` | Reference application template | Upstream workspace source retained |

See the [course and source map](docs/COURSE_MAP.md) for a more detailed technical inventory.

## Workspace layout

```text
001_za_led_blinky/             GPIO and Devicetree application
002_za_threads_workq_ledburst/ Threads, message queue and work-queue application
003_za_tilt_brick_breaker/     Tilt-controlled display game
app/                           Reference application template
boards/                        Custom and example board definitions
drivers/                       Out-of-tree blink and sensor drivers
dts/bindings/                  Custom Devicetree bindings
include/                       Shared driver and library headers
lib/custom/                    Custom library example
scripts/                       West extension commands
tests/                         Ztest/Twister test example
doc/                           Doxygen and Sphinx scaffolding
docs/                          Portfolio, upstream and validation documentation
```

## Building and flashing

The Zephyr RTOS source, HALs, SDK, compiler toolchain, and West environment are not bundled in this repository. Install them using the course instructions and the upstream documentation.

Once the workspace is configured, the upstream pattern is:

```bash
west build -b fastbit_stm32nano <path-to-this-repository>/001_za_led_blinky
west flash
```

Replace the application path and board target for the relevant lesson. The original upstream commands remain in [`docs/UPSTREAM_README.md`](docs/UPSTREAM_README.md).

**No build, flash, Twister run, or hardware result is claimed from this cleanup.** The upstream GitHub workflow exercises `app/` and `tests/`; it does not establish that all three course applications were built or tested in this portfolio package.

## Personalization performed

- Added this course-based personal portfolio overview.
- Preserved the upstream README under `docs/`.
- Added course/source mapping, attribution, and validation notes.
- Preserved the upstream Apache-2.0 license and added a portfolio `NOTICE`.
- Removed an upstream local editor settings file containing machine-specific paths.
- Left the application, driver, board, Devicetree, CMake, Kconfig, library, and test source contents unchanged.

## Making the engineering work personally verifiable

Future personal changes should be committed separately from the upstream baseline. For each modification or lab completion, record:

- The exact board, shield, sensor, display, and wiring used.
- Zephyr and SDK versions plus the complete build/flash commands.
- Build logs, Twister results, console output, or debugger evidence.
- Personal code changes and the reason for each change.
- Hardware photographs or demonstrations where available.
- Fault cases investigated, fixes made, and any remaining limitations.

This keeps course-derived foundations, personal implementation, and validation evidence distinguishable.

## Validation and attribution

See [`docs/VALIDATION.md`](docs/VALIDATION.md) and [`docs/UPSTREAM.md`](docs/UPSTREAM.md).
