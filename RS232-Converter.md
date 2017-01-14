RS232 port of the PC must be converted to 3.3V of arduino.

I ordered cheap tiny chinese MAX3232 boards (1USD for 5pcs incl. shipping). After a long struggle my scope showed the RS232 output voltage pump gets influenced by incoming RS232 signal, basically "looping" the signal back to the RS232 RX pin. The board tested did not work properly in duplex mode. Adding another board for the other direction solved the problem for almost no cost - i.e. two boards, each in simplex mode for one direction. Since then the communication was rock solid.

I could not make the RS232 port work with DTR properly (it kept resetting arduino). As a result only TX + RX lines are used/converted. Arduino is programmed from a development machine using proper USB-serial adapter with the DTR pin.

