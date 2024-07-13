
## Usage

To use JQBSTM32_Framework in your project, follow these steps:

1. **Set up the environment**
    - Install Visual Studio Code and the PlatformIO extension.
    - Install STM32CubeMX.
    
2. **Create a new project**
    - Use the provided scripts and project templates to quickly start working.
- Configure STM32CubeMX to generate the startup code for your project.


3. **Directory structure**
    - Hardware resources are located in the `Hardware` directory.
    - Peripheral libraries are located in the `Utils` directory.

4. **STM32CubeMX**: The project is configured using STM32CubeMX. It can be further customized using this tool.

5. **Visual Studio Code and PlatformIO**: Visual Studio Code with the PlatformIO plugin is required to compile and upload the software to the device.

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
