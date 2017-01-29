Common chinese clone Arduino Mini Pro 5V (!) running at 3.3V (1.5 USD incl. shipping). The 5V Arduino Mini Pro is clocked at 16 MHz (while the 3.3V version at 8MHz). We need maximum performance for fast TFT refresh - the 5V arduino runs just fine at 3.3V.

## Arduino - LCD - Touch Buttons Assembly
The assembly must be as low as possible to fit between the front panel and the PC board.

Desolder the SD card slot from the LCD board. Cover the board with insulating tape:
[[/images/ard1.jpg]]

A universal pcb is put onto the LCD pinheader. The touch buttons board is placed between the LCD board and the universal board. The VCC pin is shortened not to reach the Arduino board. The Arduino board is put onto the remaining 5 pins of the touch buttons board (GND + OUT1-4), sticking through the universal board.

[[/images/ard2.jpg]]

[[/images/ard8.jpg]]

[[/images/LCD-pinouts.png]]

Some of the connections are made on the universal board, some by wires - see the pictures.
### Connections
####Arduino - LCD
* D7 - LCD RST
* D8 - LCD A0
* D9 - LCD CS
* D11 - LCD SDA
* D13 - LCD SCK
* VCC - VCC
* VCC - LED
* GND - GND


####Arduino - Touch Board
* D2 - S1
* D3 - S2
* D4 - S3
* D5 - S4
* VCC - VCC
* GND - GND

####Arduino - Volume Pot
* A3 - Pot middle pin
* GND - Pot lower pin
* VCC - Pot upper pin

####Arduino - RS232 board
* TXO - RX
* RXI - TX
* VCC - VCC
* GND - GND

[[/images/ard3.jpg]]

[[/images/ard4.jpg]]

[[/images/ard5.jpg]]

[[/images/ard6.jpg]]

[[/images/ard7.jpg]]