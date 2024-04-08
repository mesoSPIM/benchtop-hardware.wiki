# Connecting ASI Tiger controller to the stages
The ASI controller has its own stage notation, which maps to Benchtop via the following table
| ASI stage | ASI joystick | Benchtop stage |
|----| -- | -----|
| V/W | Up/Down |  Y (vertical sample motion) |
| X | Left/Right | X (horizontal sample motion) |
| Y | Left wheel | F (focus) |
| Z | Right wheel | Z (motion along detection axis, slicing) |
|T (or R)| No control | Theta (rotation) |

## Connecting stages to ASI Tiger controller
![ASI Tiger front panel](images/photos/stages/ASI-Tiger-conf1.svg)


## Configuring the ASI joystick
1. Open the ASI Tiger Console and connect to your Tiger controller via serial port:
![image](https://github.com/mesoSPIM/benchtop-hardware/assets/10835134/91124660-0541-4920-894b-c7759d21cbe1)

2. Send the following commands to the controller:

```
J V=103 W=0
J X=102
J Y=123
J Z=122
J T=100
1 SS Z
2 SS Z
3 SS Z
SAVESET
RESET
```

![image](https://github.com/mesoSPIM/benchtop-hardware/assets/10835134/49a1f0f9-0fbd-4be2-b9fc-3e3fbb12b919)

