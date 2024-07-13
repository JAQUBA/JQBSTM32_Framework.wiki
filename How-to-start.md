## Example Project

### Step 1: STM32CubeMX Configuration

1. Launch STM32CubeMX.
2. Select the microcontroller: `STM32F103C8Tx`.
3. Configure peripherals: e.g., `TIM4`.
4. Project configuration
5. Generate the code.

### Step 2: PlatformIO Configuration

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
    ```
