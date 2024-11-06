## Tools of trade
- 2x Thorlabs t-shirt alignment targets [CPA1](https://www.thorlabs.com/thorproduct.cfm?partnumber=CPA1)
- 2x custom 3D-printed 60-mm cage slit alignment targets [LCPA1-slit](https://github.com/mesoSPIM/benchtop-hardware/tree/main/Benchtop-2024(default-version)/custom-parts/alignment_tools), based on Thorlabs [LCPA1](https://www.thorlabs.com/thorproduct.cfm?partnumber=LCPA1) design.
- 1x Thorlabs [LCPA1](https://www.thorlabs.com/thorproduct.cfm?partnumber=LCPA1) 60-mm cage alignment plate.
- 1x Thorlabs [LCPA2](https://www.thorlabs.com/thorproduct.cfm?partnumber=LCPA2) 60 mm cage fluorescent alignment plate.

![targets](images/alignment/tshirts.jpg)

## Alignment of the folding mirrors
⚠️ These steps can be dangerous if you use high laser power. The laser intensity should be as low as possible. Set the intensity like in a weak laser pointer, or around 2 mW.
- Start the `mesoSPIM_control` software, switch excitation to left arm, and choose red, yellow or green laser at low intensity. Press **Live** button to trigger laser signal. Alternatively, use the laser combiner software to turn the laser on.
- place the two CPA1 targets at the ends of the 30-mm cage, next to **M1** and **M2** folding mirrors (Fig. a, b).
- adjust the knobs of **M1** (Fig. c) to align the laser beam to the second (more distant) target (Fig. b, correct alignment). Now the beam is co-axial to the 30-mm cage.
- observe the laser beam bleed-through at the back of mirror **M2** (Fig. d, small arrow). Move the mirror **M2** left/right (Fig. d, large arrow) on its carriage until the beam is centered and hits the upper quarter of the mirror back side. This corresponds to the mirror's optical center. Fix the carriage locking screw.
- ⚠️ **Turn off the laser!** After making sure the laser is off, look down at the galvo. Mirror M2 must be directly under the galvo (not shown). Move linear **stage 4** for M2 position adjustment. ⚠️ This is the most dangerous step, where laser can directly hit your eye. Make sure to turn the laser off before this step.
- Turn the laser back on, and room lights off. The laser beam must be located at the center of the galvo, seen as a weak bleed-through at the galvo's back side (Fig. e, arrow). Adjust the beam position (actually angle) using **knob 3**.

From this point, **knob 3** and linear **stage 4** of folding **mirror M2** will be the main alignment mechanisms.


![Alignment 30 mm cage](images/alignment/alignment-excitation-laser.png)


## Alignment of the light-sheet in the 60-mm cage
These steps guide you through horizontal alignment of the light-sheet in the sample space, between the two excitation objectives.
- Place the two custom 3D-printed 60-mm cage slit alignment targets [LCPA1-slit](https://github.com/mesoSPIM/benchtop-hardware/tree/main/Benchtop-2024(default-version)/custom-parts/alignment_tools) into 60 mm cage, as close to excitation objectives as possible.
- start the `mesoSPIM_software` in **Live** mode to generate a light-sheet in the left arm.
- using **knob 3** and linear **stage 4** described above, adjust the light-sheet horizontal angle and position until it clearly goes through both slits. There should be no laser visible outside of the slits (this indicates misalignment). See figure below.

![Alignment 60 mm cage](images/alignment/alignment-excitation-laser-60mm-cage.png)

## Alignment laser collimator
Sometimes your main laser combiner is not available, but you need a collimated laser beam. You can build a low-cost laser collimator from the following parts:
- Thorlabs achromat 80 mm [AC254-080-A-ML](https://www.thorlabs.com/thorproduct.cfm?partnumber=AC254-080-A-ML), or 100 mm [AC254-100-A-ML](https://www.thorlabs.com/thorproduct.cfm?partnumber=AC254-100-A-ML). The 80 mm gives more compact device, while the 100 mm gives better beam quality with less spherical aberration.
- lens tubes: [SM1L20](https://www.thorlabs.com/thorproduct.cfm?partnumber=SM1L20) + [SM1L10](https://www.thorlabs.com/thorproduct.cfm?partnumber=SM1L10) for 80 mm achromat, or [SM1L40](https://www.thorlabs.com/thorproduct.cfm?partnumber=SM1L40) for 100-mm achromat
- [P3-460Y-FC-1](https://www.thorlabs.com/thorproduct.cfm?partnumber=P3-460Y-FC-1) SM Patch Cable, 488 - 633 nm, FC/APC, Ø900 µm Jacket, 1 m
- [SM1FCA](https://www.thorlabs.de/thorproduct.cfm?partnumber=SM1FCA) FC/APC Fiber Adapter Plate with External SM1 (1.035"-40) Threads, Wide Key (2.2 mm) 
- laser fault detector (power 10 or 20 mW), e.g. from [AliExpress](https://www.aliexpress.com/w/wholesale-laser-fault-detector.html) for about 10$.

![laser collimator](images/alignment/alignment-laser-tool.png)

[Further reading about alignment tools in mesoSPIM V5 wiki](https://github.com/mesoSPIM/mesoSPIM-hardware-documentation/wiki/general_alignment)



