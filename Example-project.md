# Sample C++ Project using PlatformIO and STM32CubeMX

## Prerequisites

- STM32CubeMX
- PlatformIO installed in Visual Studio Code

## Step 1: Project Setup in STM32CubeMX

1. Launch STM32CubeMX.
2. Select the microcontroller: `STM32F103C8Tx`.
3. Configure peripherals: Settings for `TIM4`.
4. Project configuration:
    - Set the project name to `STM32Blink`.
    - Choose the project location.
    - Set the IDE to `EwARM` (or other if used).
5. Generate the code by clicking `GENERATE CODE`.

## Step 2: Project Setup in PlatformIO

1. Create a new project in PlatformIO.
2. Configure the `platformio.ini` file:

```ini
[platformio]
src_dir = ./
include_dir = Core/Inc

[env:genericSTM32F103C8]
platform = ststm32
board = genericSTM32F103C8
framework = stm32cube
lib_deps = 
    https://github.com/JAQUBA/JQBSTM32_Framework.git
build_flags = 
    -DTASK_TIMER=htim4
