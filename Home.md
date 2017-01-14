# Overview
The PLabs Player is a DIY all-in-one audio appliance based on an inexpensive thin-client PC running Voyage Linux . The device is controlled by touch buttons, volume knob and LCD. No monitor/other PC needed.

The device is turned off/on by the PC power button configured to suspend to RAM/resume. The root filesystem on the CF card is mounted read-only to avoid file corruption at abrupt poweroff and to maintain the CF card lifetime.

For now the device has no remote control.

[[/images/3.jpg]]
* [Thin-Client PC](Thin-Client-PC) Futro S450/550 fitted with:
* [Class-T Amplifier TK2050](Class-T-Amplifier-TK2050) (powered by another PSU) <- internal soundcard line-out -> Speaker delay circuit -> speaker terminals
* [Slimline CD/DVD drive](Slimline-CD-DVD-drive) with SATA(IDE)/USB adapter -> internal USB header
* [1.8" 160x128 TFT LCD](1.8"-160x128-TFT-LCD-with-ST7735-controller) -> Arduino SPI
* [4 Touch Buttons](Touch-Buttons) for control -> TTP224 board -> Arduino digital pins
* [Volume Pot](Volume-Pot) -> Arduino analog input
* [Arduino](Arduino) -> Serial port -> MAX3232 adapters -> RS232 port internal header
* [3.3V <-> RS232 Converter](RS232-Converter)
* [Speaker Delay Circuit](Speaker-Delay-Circuit)
* [External Relay-Activated Power Supply for the Amp](External-Relay-Activated-Power-Supply-for-the-Amp)
