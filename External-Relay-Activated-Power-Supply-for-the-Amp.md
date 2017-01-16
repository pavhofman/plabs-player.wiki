I tried really hard to solve ground loops within the PC to be able to supply the amp from the same PSU as the PC itself. Unfortunately no measure worked satisfactorily (thick grounding wires, multi-stage filters, regulators).

The amp must be mounted isolated from the PC case and powered by another power supply. The only ground connection of the amp and the PC are shields of the input coax wires.

Since the PC itself is galvanically isolated from the earth (the original PSU uses no ground wire), the amp PSU can be grounded. A standard decent switched-mode 20V/4A brick works just fine. I estimate max. output power at 2 x 20W at 20V which is actually pretty loud :-)

In order to minimize power consumption when the machine is off (suspended to RAM), the amp power supply is disconnected from mains by a relay powered by 5V taken from the PC. The relay is placed outside of the PC. The amp PSU and the 5V relay control are connected via 4-pin power socket available for free on any old PC motherboard/PSU. The female socket is soldered to a strip of testing board. The socket is put through a square hole in the PCI-slot bracket and the board is bolted to the bracket.

Two pins of the socket are wired to +5V deactivated in sleep and the other two pins are wired to the amp power terminals.

[[/images/9.jpg]]