This project demonstrates how to use External Interrupts (EXTI) on the STM32F446RE Nucleo Board using STM32CubeIDE and the HAL Library.

The onboard LED (PA5) is normally OFF. When the user button (PC13) is pressed, an interrupt occurs, changing a flag variable that controls the LED blinking.

This project helps beginners understand interrupt-driven programming instead of continuously polling the button.

Hardware Used
STM32 NUCLEO-F446RE
ST-Link Programmer (On-board)
USB Cable
PC with STM32CubeIDE

Software Used
STM32CubeIDE 2.1.1
STM32 HAL Drivers
Embedded C
