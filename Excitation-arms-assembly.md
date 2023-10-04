# Excitation arm components
Left and right arms are symmetrically identical, so only the components of left arm are shown below. Red color indicates custom-made or modified components. Unless specified, other part numbers are from Thorlabs catalogue.

![Excitation arm assembled](https://github.com/mesoSPIM/benchtop-hardware/blob/main/Benchtop/CAD-model-Inventor/mesoSPIM/presentations/excitation-views/excitation-arm-assembled-view.svg)

[![Excitation arm exploded (VIDEO)](https://github.com/mesoSPIM/benchtop-hardware/blob/main/Benchtop/CAD-model-Inventor/mesoSPIM/presentations/excitation-views/excitation-arm-exploded-view.svg)](https://www.youtube.com/watch?v=lzgfGrGyAVk)

# Assembly steps: fiber adapter, ETL, and first relay lens
1. Start with the fiber adapter plate **SM1FCA** inserted into the 2" long SM1 tube on one side, and achromatic lens **AC254-060-A-ML** on the other. The exact distance between them will be adjusted later with shearing plate interferometer.
2. Attach the **SM1A10** thread adapter and the Optotune electro-tunable lens (ETL).
3. Attach the thread adapters and **SM1L10** SM1 1" tube.
4. Attach the kinematic mirror mount
5. Release the holding lever
6. Unscrew the plastic-tip screw to make space for the elliptic mirror, so the mirror sits flat in the mount.
7. Put the holding lever back, to fix the mirror in place
8. Attach rods
9. Mount the achromat in the cage plate
10. Place the 100-mm achromat with the ♾️ ⬆️ facing the toward ETL (collimated beam side).
11. Tighten the screws.

![Assembly 1](images/assembly-excitation/ExcitationArmAssembly1.png)

***
# Assembly steps: second relay lens, shearing interferometer
1. If available, use a laser collimator and a shearing interferometer. See mesoSPIM V5 [alignment tools wiki](https://github.com/mesoSPIM/mesoSPIM-hardware-documentation/wiki/general_alignment#simple-collimator-using-a-thorlabs-compact-diode-laser) for details. 
2. Insert the second 100-mm achromat with the ♾️ ⬆️ facing away from ETL. Direct the beam into the shearing interferometer.
3. Non-collimated beam, the distance between the two 100-mm achromats is incorrect. 
4. Move the second achromat closer or further away until the stripes align with the center line of the shearing interferometer. The beam is now collimated.
5. Mark the distance where the second achromat is located. If laser collimator and interferometer are not available, you need to place the achromat in the position shown, with rod end screws sticking out 3 mm.
6. Ah, and don't forget to put the two empty cage plates in between the lenses, they will be used for mounting the arm on the breadboard. Now you can finally fix the second relay lens in its place.
7. Attach 40-mm optical posts to the empty cage plates.

![Assembly 2](images/assembly-excitation/ExcitationArmAssembly2.png)

***
# Assembly steps: mounting on the breadboard, second folding mirror, linear stage, galvo mount
![Assembly 3](images/assembly-excitation/ExcitationArmAssembly3.png)

# Modifying the Nikon 50 mm objectives
Refer to the mesoSPIM V5 wiki about 2x Nikon 50 mm f/1.4 G DLSR lenses [modification](https://github.com/mesoSPIM/mesoSPIM-hardware-documentation/wiki/50mm_lens_modification)

# Installing the modified Nikon 50 mm into cage assembly
1. Remove the small screws from the Thorlabs **SM2NFM** F-mount female adapter, and keep the ring and the screws. 
2. Remove the small lever from the F-mount ring.
3. Mount the F-mount ring into the machined cage plate adapter. Use the screws you removed earlier.
4. Insert and fix the modified Nikon objective into the F-mount.
5. Mount the Nikon objective, the galvo assembly and the back LCP31/M plate on the cage rods.
6. Attach the optical post.
7. Place the assembly on the breadboard, with the galvo shifted about 5 mm to the left, compared to the center of the folding mirror.
8. The height of the 60 mm cage plate must be 99-100 mm from the breadboard.
9. The cage rods can be aligned to the breadboard using a smaller breadboard (or another rectangular machined piece of metal) and a try square.

![Nikon Objective Installation](images/assembly-excitation/nikonObjectiveInstallation.png)

# Right arm: linear stage conversion
The linear stage XRN25C/M for the right arm must be "converted", so the micrometer with the locking plate sides are swapped (micrometer moves to the right side of the stage). Back out the micrometer to the 25 mm reading before removing all three button head screws from the locking plate. Failure to do this will cause the stage to quickly retract to its minimum position when the micrometer is removed, potentially damaging the mechanism.

![image](https://github.com/mesoSPIM/benchtop-hardware/assets/10835134/763d1636-cd9c-46cb-9a1a-7337680bafbc)

# Technical notes
## Fiber and collimation lens selection
Single-mode (SM) fibers have small core diameter which allow only propagation of a Gaussian (TEM00) laser mode. This makes the output beam a high-quality Gaussian beam well suited for light-sheet excitation. The SM fibers are characterized by their (beam) NA and operating wavelength range (e.g. 400-680 nm). To create a collimated beam of required diameter, the collimator lens needs to be matched to the beam NA and required beam diameter D (Figure).

![Fiber and collimation lens](images/2D/fiber-collimator.svg)

Lens can be characterized by f-number ![f-number formula](https://render.githubusercontent.com/render/math?math=f_n=f/D) (f is focal length, D is the effective aperture diameter), which relates to NA as ![NA to f-number formula](https://render.githubusercontent.com/render/math?math=NA=1/(2f_n)). Rearranging these equations and assuming that lens NA is equal to fiber NA, we obtain formula for collimator lens focal length ![lens f formula](https://render.githubusercontent.com/render/math?math=f=D/(2NA)). 

The Optotune ETL has maximum aperture 16 mm, so we would like to create a collimated beam of diameter D=15 mm. For SM fibers ([Thorlabs](https://www.thorlabs.com/newgrouppage9.cfm?objectgroup_id=334)) NA is typically 0.10-0.14, so the collimator lens focal length has to be f=50-75 mm. A lens of a middle f-value, 60-mm achromatic doublet ([Thorlabs AC254-060-A](https://www.thorlabs.com/thorproduct.cfm?partnumber=AC254-060-A)) is therefore a suitable choice. If you are using SM fibers that have different NA, choose your collimator lens accordingly.

TODO