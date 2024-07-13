# Przykładowy projekt w języku C++ z wykorzystaniem PlatformIO i STM32CubeMX
## Wymagania wstępne

- STM32CubeMX
- PlatformIO zainstalowane w Visual Studio Code
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/1.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/2.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/3.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/4.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/5.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/6.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/7.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/8.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/9.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/10.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/11.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/12.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/13.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/14.png)
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/15.png)


## Krok 1: Konfiguracja projektu w STM32CubeMX

1. **Uruchom STM32CubeMX**.
2. **Wybierz mikrokontroler**: W naszym przypadku `STM32F103C8Tx`.
![STM32CubeMX Pinout1](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/9.png)
![STM32CubeMX Pinout2](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/9_2.png)

3. **Skonfiguruj peryferia**: W naszym przypadku ustawienia dla `TIM4`.

![TIM4 Configuration](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/10.png)

4. **Konfiguracja projektu**:
   - Ustaw nazwę projektu na `STM32Blink`.
   - Wybierz lokalizację projektu.
   - Ustawienie IDE na `EwARM` (lub inne, jeśli jest używane).

![Project Configuration](https://github.com/JAQUBA/JQBSTM32_Framework/blob/master/docs/images/14.png)

5. **Generowanie kodu**:
   - Kliknij `GENERATE CODE` w STM32CubeMX.

## Krok 2: Konfiguracja projektu w PlatformIO

1. **Utwórz nowy projekt** w PlatformIO.
2. **Skonfiguruj plik `platformio.ini`**:
   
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
