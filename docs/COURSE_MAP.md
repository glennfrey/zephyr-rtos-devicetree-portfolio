# Course and Source Map

This inventory is based on the retained upstream source. It describes technical coverage, not independently completed hardware validation.

## 001 — LED blinky and Devicetree foundations

**Application:** `001_za_led_blinky/`

Source evidence:

- Checks for the `led0` Devicetree alias at compile time.
- Uses `GPIO_DT_SPEC_GET`, `gpio_is_ready_dt`, `gpio_pin_configure_dt`, and `gpio_pin_toggle_dt`.
- Reads a blink period through `DT_PROP_OR` and a label through a Devicetree property.
- Uses `k_msleep` for periodic LED control and prints state to the console.
- Includes a FastBit STM32 Nano board overlay and a custom GPIO LED binding.

## 002 — Threads, message queues and delayable work

**Application:** `002_za_threads_workq_ledburst/`

Source evidence:

- Initializes LED and button devices from Devicetree specifications.
- Defines a button-event message queue with `K_MSGQ_DEFINE`.
- Defines a button-event thread with `K_THREAD_DEFINE`.
- Passes button events from the button callback to the thread using `k_msgq_put`/`k_msgq_get`.
- Uses `k_work_delayable` and `k_work_reschedule` for timed LED bursts.
- Uses spinlocks around shared burst-state updates.
- Separates button, LED, flash, interrupt, and thread logic across source modules.

## 003 — Tilt-controlled brick breaker

**Application:** `003_za_tilt_brick_breaker/`

Source evidence:

- Separates display, input, game, rendering, utility, and event code.
- Initializes display and tilt input before entering the game loop.
- Implements startup, countdown, gameplay, and end screens.
- Uses a frame schedule based on `k_uptime_get`, `FRAME_MS`, and kernel sleep.
- Enables display, SPI, I2C, sensor, and MPU6050-related configuration in `prj.conf`.
- Includes course documentation and display-performance analysis.

The source establishes the application architecture. No personal game completion, display test, sensor calibration, or hardware demonstration has been supplied to this cleanup.

## Custom board bring-up

**Directory:** `boards/vendor/fastbit_stm32nano/`

The FastBit STM32 Nano board DTS identifies an STM32F303xC-based target and defines:

- Board model and compatible string.
- Console, SRAM, and flash choices.
- GPIO LEDs and a user button with aliases.
- RCC clock settings.
- USART1 pin control and 115200-baud configuration.
- I2C1 pin control and an MPU6050 node at address `0x68`.

The workspace also contains the example `custom_plank` board and common board-runner support.

## Out-of-tree drivers and bindings

- `drivers/blink/` — custom blink GPIO LED driver.
- `drivers/sensor/example_sensor/` — example sensor driver.
- `dts/bindings/blink/` and `dts/bindings/sensor/` — associated Devicetree bindings.
- `include/app/drivers/blink.h` — public blink-driver interface.
- `zephyr/module.yml` — Zephyr module integration.

## Library and testing

- `lib/custom/` — custom library implementation.
- `tests/lib/custom/` — Ztest coverage for standard and configured override behavior.
- `app/` — reference application using the example sensor and blink driver.
- `.github/workflows/build.yml` — upstream Twister workflow for `app/` and `tests/`.

The upstream CI configuration does not, by itself, prove that `001`, `002`, and `003` build successfully in this package.
