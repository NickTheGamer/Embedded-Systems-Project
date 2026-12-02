# Embedded Systems Project

Embedded C firmware for a two-player game on an ATmega32U2 microcontroller, using a navigation switch for input, an LED matrix for display and infrared for board-to-board communication.

## Features

- **Infrared communication:** choices are exchanged over IR UART, with rate-limited sending and validation of received data
- **Input and display:** the navigation switch cycles and locks in a choice, shown on the LED matrix, with a status LED and scrolling result text
- **Game logic:** first to 3 wins, with restart on button press
- **Fixed-rate main loop:** a 300 Hz loop that schedules display, input and IR tasks on separate tick counters
- **Modular design:** separate C modules for IR, navigation, display, LED and scoring

## Build

Built with avr-gcc and make. Requires the university's board and driver library, which aren't included.

## About

Group university project in embedded systems, 2024, with Justin Cercado. The board's base firmware (memory-mapped hardware access, display and IR drivers) was provided; the game modules, communication protocol and main loop are our own.
