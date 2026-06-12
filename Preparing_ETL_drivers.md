# Preparing the mesoSPIM ETL drivers
This process is identical to the mesoSPIM V4/5 [instructions](https://github.com/mesoSPIM/mesoSPIM-hardware-documentation/wiki/mesoSPIM_preparing_ETL_drivers).
The mesoSPIM uses two electrically tunable lenses by Optotune to control the waist position of the excitation light-sheet (one in each excitation arm).
The drivers (Optotune Lens Driver 4i) need to be modified with an BNC to analog input cable to allow control of the lenses via the National Instruments DAQmx analog outputs.

[Documentation](https://www.optotune.com/images/products/Optotune%20Lens%20Driver%204%20manual.pdf) and [Software](https://www.optotune.com/software-center) for the lens drivers are available.

## Necessary parts and tools
* 2x Lens Driver 4i
* 2x BNC Female connectors with wire leads soldered to the GND and signal pins
* Screwdriver
* Soldering equipment
* An adjustable 0-5 V source, this can be NI-DAQmx controlled or a function generation
* 1x BNC cable

## Modification of the Lens Driver 4i

### Overview of the opened lens drivers:
![All necessary components](images/etl_driver/etl-driver-opened.jpg)

1. Open the Lens Driver housing at the Hirose connectors and remove the cover (see part 2.5. of the [Optotune documentation](https://www.optotune.com/images/products/Optotune%20Lens%20Driver%204%20manual.pdf))
2. Push the wires through the opening at the bottom near the Hirose connector
3. Solder the signal wire to the **Analog In B** pin (labeling is on the bottom of the PCB)
4. Solder the GND wire to the **GND** pin (unlabeled pin next to the "Analog In A" and "Analog In B" pins )
5. Close the housing

⚠️ This is a tricky soldering job which can be challenging for beginners. If in doubt, ask a friend with engineering background who has soldering skills:
- wires should be soft (multi-stranded copper and soft insulation) so they can be bent at 90 degrees without too much strain.
- soldering must be well done, no cold junctions, otherwise you risk wire detachment and short-circuit of 5V analog signal on the driver's metal housing.
- for additional protection, put a patch of insulation tape on top of soldered contacts.

### Lens driver with input
![Soldered driver](images/etl_driver/etl-driver-soldered.jpg)

### Implementation 1, with soft-jacket wires:
<img width="1570" height="1248" alt="image" src="https://github.com/user-attachments/assets/d312d2e8-2443-4005-941e-dc959a3e2d28" />

## Software control: new way (from Sept. 2024)
Run the Optotune-provided utility [exe-file](https://github.com/mesoSPIM/benchtop-hardware/tree/main/Benchtop-2024(default-version)/component-custom-firmware/Optotune). 
Two ETL drivers and two lenses must be connected and powered up for this utility to work. To figure out correct COM ports of your ETL drivers, use Windows Device Manager.
The ETL driver input voltage (0-5 V) is mapped to correct current values (-292 mA to 292 mA) by factory default, no signal generator is needed.

(credits for this update to Optotune and Kai Schleicher)

## Software control: old way (2015-2024)
6. Connect the lens driver to a PC via a USB port
7. Run the "Lens Driver Controller Software"
8. Connect to the lens
10. Attach the function generator to the BNC input you soldered using a BNC cable
11. In Extras/Sensor Control Configuration, enter the following values
by setting the lens to the corresponding current and applying the corresponding voltage to the analog input, save using "Record Entry"

| Analog IN        | Current    |
| ------------- |:-------------:|
| 0  (OV)           | -292 mA (minimum) |
| 512 (2.5V)      | 0 mA      |
| 1023 (5V) | 292 mA      |
|   |   |
12. Switch operation to "Analog" mode and test e.g. with a sinusoidal signal whether the lens can be controlled from the function generator
13. Set the lens drivers to analog mode **permanently**: unplug the driver from the USB port **without closing the connection in the Optotune software**. 
14. Connect the driver to a powered USB hub (no connection to a PC) and test
whether the lens can be controlled with an analog input
15. Repeat all steps with the second driver
