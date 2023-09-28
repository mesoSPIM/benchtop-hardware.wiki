# Step-by-step assembly instructions

The detection path can have two interchangeable configurations:

## Assembly (exploded view)
[![image](https://github.com/mesoSPIM/benchtop-hardware/assets/10835134/55c3a7ad-75dd-47d4-8228-b263b8279ec5)](https://youtu.be/lTTq0r72bNU)

![Detection arm exploded view](images/3D/detection-exploded-view.svg)

## Installing the F-stage 
The F (focus) stage is the first step of Benchtop building. The center of the rail XT66 must be along the breadboard center line.

:exclamation: The angles of mechanical components should be kept at right angles to simplify optical alignment later. Use the *try square* to keep edges of components at right angles, before bolting them together.

![settingFstage](images/assembly-detection/settingFstage.svg)


![mounting camera](images/assembly-detection/cameraMounting.svg)

# Configurations: microscope objective vs telecentric lens
## Microscope objectives 
Large-FOV plan apochromat infinity-corrected objectives with a suitable tube lens.
* magnification range: 2x - 20x
* NA range: 0.05 - 0.28
* lateral resolution: 2.5 - 1.5 microns
* filter wheel: 5-pos Zwo EFW mini
* filter wheel mounting: in the infinity space (between objective and tube lens)
* filter diameter: 25 mm

## Telecentric lenses
Industrial telecentric lenses with high field flatness.
* magnification range: 0.9 - 2x
* NA range: 0.04 - 0.1
* lateral resolution: 5.5 - 2.5 microns
* filter wheel: 5-pos 3D printed wheel controlled by a Dynamixel servo.
* filter wheel mounting: between the sample and the objective, on the optical table.
* filter diameter: 50 mm

![Detection path CAD](images/3D/detection-path-CAD.png)

In both configurations the camera and objective are mounted on a focusing linear stage which adjusts the objective position to match the light-sheet illumination plane.

Red parts are 3D printed holders for the objective and the camera. 

:warning: The objective holder rail carrier should be clamped tight, while the camera holder carrier should be left loose on the rail to avoid over-constraining. 

## Detection objectives comparison summary 
[Detection-obj-overview.xlsx](https://github.com/mesoSPIM/benchtop-hardware/blob/main/Benchtop/parts-list/Detection-obj-overview.xlsx).

## Recommended parts list
[Benchtop-partslist-latest.xlsx](https://github.com/mesoSPIM/benchtop-hardware/blob/main/Benchtop/parts-list/Benchtop-partslist-latest.xlsx)

⚠️ The early version of Benchtop used Mitutoyo **BD (Bright and Darkfield) Plan Apo**  objectives for historical (ease of ordering) reasons. These objectives are now replaced by the **M Plan Apo** series. The BD and M series have identical optical specs, but BDs are thicker, use less common mounting thread, and need a 3D printed cover ring to block unwanted light coming through their illumination ring.
