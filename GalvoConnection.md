## Connecting 15-mm Thorlabs galvos (QS15X)
### Power supply
The default Thorlabs power supply for QS15X is a bulky and heavy linear PSU.

:warning: This PSU has bare terminals sticking out, including live wires (110/220V). Make sure to follow safety rules and preferably talk to electrical engineer if you use it. Improper wiring and terminals isolation can lead to short-circuit and fire.

![image](https://user-images.githubusercontent.com/10835134/224296149-dac4224c-a5ed-465e-a0f0-18fcc5e4c36a.png)

:bulb: The PSU for older galvo models [GPS011](https://www.thorlabs.com/thorproduct.cfm?partnumber=GPS011) (unfortunately now deprecated) gives enough voltage and power (+/-15V, 3A) and is nicely packed in a 2-output enclosure. Its power cable needs a home-built adapter: 3 thick wires soldered to the power cables of QS15X servo, inserted into Molex connector and isolated with electric tape (Fig below). Note that wire color code does not match between PSU and servo cable (black -> white)! Double-check the polarity with multimeter before plugging the power into the servo board.

:wrench: Other power supplies can be used, if they provide voltage between $\pm$ 15V to $\pm$ 24V DC and current 3-4 A. Linear power supplies are preferred over switching ones, because they provide more stable voltage (less noise).

### AO command cable
The QS15X command cable has 3 terminals (+CMD, GNA, -CMD).

:warning: Maximal input voltage for these galvos is 5V. Make sure galvo settings in mesoSPIM config file do not exceed this value, otherwise the servo board can be damaged.

In our case, the AO command is single-ended (+/-CMD, GND), so -CMD (Pin3) must be grounded and R77 jumper must be shorted, according to the servo board manual.

:warning: The R77 jumper is very small, be careful when applying soldering bridge so you don't damage nearby components.

![Galvo wiring](images/2D/galvos-wiring.svg)

:warning: Each galvo comes with its matched servo board (with identical serial number). Mixing galvos/servo boards with different SN will affect galvo accuracy and peformance. If in doubt, double-check SN written on the galvo vs the servo board.

### Servo board heat sinks
Servo boards MUST be mounted on adequate heat sinks for proper heat dissipation. Their location should be away from optical path, ideally at the backplane of the system, so they do not heat up the optical components (which can lead to misalignment). 

![Servo heatsinks](images/photos/galvos/servo-heatsink1.jpg)

Galvos must also have heat sinks on them, and adequate ventilation should be provided to let hot air out of the system.

![Galvo heatsinks](images/photos/galvos/galvo-heatsink1.jpg)