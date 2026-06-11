# Recommended parts list
[Benchtop-partslist-latest.xlsx](https://github.com/mesoSPIM/benchtop-hardware/blob/main/Benchtop-2024(default-version)/parts-list/Benchtop-partslist-latest.xlsx)

⚠️ The early version of Benchtop used Mitutoyo **BD (Bright and Darkfield) Plan Apo**  objectives for historical (ease of ordering) reasons. These objectives are now replaced by the **M Plan Apo** series. The BD and M series have identical optical specs, but BDs are thicker, use less common mounting thread, and need a 3D printed cover ring to block unwanted light coming through their illumination ring.

# Step-by-step assembly instructions

## Assembly (exploded view)
[![image](https://github.com/mesoSPIM/benchtop-hardware/assets/10835134/55c3a7ad-75dd-47d4-8228-b263b8279ec5)](https://youtu.be/lTTq0r72bNU)

![Detection arm exploded view](images/3D/detection-exploded-view.svg)

## Installing the F-stage 
The F (focus) stage is the first step of Benchtop building. 

:wrench: The angles of mechanical components should be kept at right angles to simplify optical alignment later. Use the *try square* to keep edges of components at right angles, before bolting them together.

### Steps
1. Locate the top left M6 mounting hole on the breadboard as shown.
2. 3D model of the mounted F-stage
3. Adjust the angle between F-stage and its mounting plate with the try square, then tighten the bolts.
4. Align the F-stage mounting plate with the base breadboard edge, then tighten the bolts.
5. Align the **XT66SD-250** rail with the stage edge, then tighten the bolts.

❗ The center of the rail XT66 must be along the breadboard center line.

![settingFstage](images/assembly-detection/settingFstage.png)

## Mounting the camera
For camera mounting, 3 parts must be printed (**ThorlabsSM2L30-XT66P2M-BASE, ThorlabsSM2L30-XT66P2M-TOP, Iris15-XT66P2M**). See [/custom-parts/detection-objective-mounts](https://github.com/mesoSPIM/benchtop-hardware/tree/main/Benchtop-2024(default-version)/custom-parts/detection-objective-mounts) for the STL models. 

🔧 We use Prusa 3D printer with PETG filament, since dimensional accuracy is not very critical for these parts.

### Steps
1. Print the parts, remove any strings/hair with a coarse sand paper if needed (PETG tends to print with a lot of stringing)
2. Bolt the **ThorlabsSM2L30-XT66P2M-BASE** and **ThorlabsSM2L30-XT66P2M-TOP** together with M6 screws/nuts, and attach the base to the **XT66P2/M** rail carriage.
3. Screw the two SM2 tubes together, attach the F-mount, and place it into the 3D printed mount on the **XT66P2/M** rail carriage.
4. The **Iris 15** camera has imperial mounting thread 1/4-20, which is rather shallow. Cut 5 mm off the 50-mm long 1/4-20 mm bolt (the longest in Thorlabs 1/4-20 kit), using wise and a hand saw (for metal). Use the shortened bolt to mount the Iris 15 camera on the **Iris15-XT66P2M** pedestal and the **XT66P2/M** rail carriage.
5. Attach the camera to the F-mount. 
6. The camera should be oriented with the longer sensor size vertically, and the data port on the top. Sensor orientation is important for the rolling shutter mode readout running horizontally.

![mounting camera](images/assembly-detection/cameraMounting.png)

***

## Mounting and focusing the tube lens
### Preparation steps
1. 3D print the adapter ([Adapter-MitutoyoMT1-SM2-v2(flex).stl](https://github.com/mesoSPIM/benchtop-hardware/tree/main/Benchtop-2024(default-version)/custom-parts/detection-accessories/Mitutoyo-MT1(tube-lens)-SM2-adapter)) for **Mitutoyo MT1** tube lens. Take SM2 retaining ring, and insert the adapter into the ring (this requires some manual force). 
2. Insert **Mitutoyo MT1** tube lens into the adapter
     * ⚠️ Be careful when handling the tube lens, avoid contamination with finger prints, dust, and adhesives. Keep the plastic cover on the lens when possible.
3. Fix MT1 in the adapter with 3x M2.5 screws. The diameter of screw **heads** must be not more than 3.5 mm! So, really small heads. If you don't have such screws, you can use an [adhesive](https://github.com/mesoSPIM/benchtop-hardware/wiki/Detection-arm-assembly#note-on-adhesives) to fix the MT1 in the adapter. Also, the adapter may be loose inside the SM2 retaining ring (3D printed parts vary in dimensions considerably) - put a drop of adhesive between the adapter and the SM2 ring, too. Wait until the adhesive is fully cured, up to 24h.
4. Insert the MT1 into SM2 tube.
5. Start turning to catch the thread.
6. Use Thorlabs Adjustable Spanner Wrench SPW801 to screw the tube lens in by about 12 mm.
7. (8,9) Unpack the Iris 15 camera and insert the frame grabber card into free PCIe slot of acquisition PC.

### Note on Adhesives
Suitable adhesives that can be used in optomechanical systems: a two-part epoxy (various brands) that cures at room temperature; Picodent Twinsil silicon dental glue; RTV silicon (various brands). ⚠️ Don't use cyanoacrylate (crazy, instant) glue around optics, it outgasses enough to leave a permanent frost on nearby optics.

![Tube lens mounting](images/assembly-detection/tubeLenseMounting.png)

***

### Tube lens distance adjustment steps
The tube MT-1 lens has a focal distance of 200 mm, which has to be set precisely relative to the camera sensor.
1. Point the camera to a distant landscape (500 m or more should suffice), use a large folding mirror if necessary (eg to avoid obstructions).
2. Insert the Photometrix USB key and install the **PVCam** Setup software.
    * Connect the power and data cables to the camera and turn the camera ON. Reboot the PC.
3. Start the **PVCamTest** software. It should recognize the connected camera. If not, reboot PC again.
4. Start imaging in **Live** mode and adjust the exposure time if the image is too dim or too bright.
5. Focus on distant, high-contrast landscape features, and adjust the software zoom factor if needed.
    * 🔧 Use Thorlabs Adjustable Spanner Wrench SPW801 to adjust the tube lens distance until you reach the best possible focus. This may take about 10 min of slowly moving the lens in and out of focus.

![Tube lens Adjustment](images/assembly-detection/tubeLenseAdjustment.png)

***

### Final steps
1. We measured the distance from SM2 tube edge to the 3D printed tube lens adapter to be 12 mm. This can be different if you use another tube lens or adapter.
2. Insert the SM2 retaining ring.
3. Fix the tube lens position with the retaining ring.
4. Final position of the MT-1 tube lens.

![Tube lens final steps](images/assembly-detection/tubeLenseFinalSteps.png)

## Setting up the filter wheel
Here we use **ZWO EFW Mini** filter wheel and a 25-mm mounted quadband filter from Chroma.

⚠️ Filters are delicate optical elements which must be handled with care, and using powder-free gloves. Avoid pressing on the filter, or leaving finger prints. If necessary, it can be gently cleaned from dust using compressed air.

If you are new to optical filters, please read this one-page manual from AHF: [Handling of Optical Filters](https://github.com/mesoSPIM/benchtop-hardware/tree/main/Benchtop-2024(default-version)/component-manuals/Filters).

### Steps
1. Unscrew the filter wheel's top plate
2. Remove the top plate, and prepare your filter (QuadLine Rejectionband ZET405/488/561/640 in 25 mm diameter, from Chroma)
3. Carefully take the filter out of the package and insert in the 3D printed adapter ring (model file [25mmFilterAdapter.stl](https://github.com/mesoSPIM/benchtop-hardware/tree/main/Benchtop-2024(default-version)/custom-parts/detection-accessories/FilterWheel(EFW-Mini)-Filter-Inserts))
    * ⚠️ I wear no gloves on the photo (my bad), but I put them shortly after, to avoid contaminating the filter.
    * ⚠️ Depending on filter manufacturer and model, the caret (arrow) must point either away or toward the detector. Check the filter documentation, e.g. Chroma emission (m) filters should be placed with the arrow pointing toward the specimen and [away from the detector/eye](https://www.chroma.com/knowledge-resources/about-fluorescence/fluorescence-filters/optical-properties-specifications). On the contrary, Semrock BrightLine, RazorEdge, EdgeBasic and H series as well as notch filters are mounted with arrow in the direction of light, [towards the detector](https://www.ahf.de/pdfs/Handling%20of%20optical%20filters.pdf).
4. Gently tighten two mounting screws (from the filter wheel box) to hold the adapter in place. Don't over-tighten to avoid filter damage!
5. Screw on two adapter rings **TMA4**
6. Attach the **SM2T2** coupler.
7. Attach the filter wheel to the SM2 tubes
8. Attach the Mitutoyo objective with **SM2A6** and **SM1A27** thread adapters (works also only with SM2A6 adapter, as on the photo, because SM1 1.035"x40TPI and M26x36TPI threads are similar).

![filter wheel](images/assembly-detection/filterWheel.png)

👏 Congratulations! The detection arm is now assembled.

***

# Configurations: microscope objective vs telecentric lens
The detection path can have two interchangeable configurations, described below.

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
[Detection-obj-overview.xlsx](https://github.com/mesoSPIM/benchtop-hardware/blob/main/Benchtop-2024(default-version)/parts-list/Detection-obj-overview.xlsx).

