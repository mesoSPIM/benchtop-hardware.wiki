## Connecting the National Instruments devices
The National Instruments (NI) devices are used for generation of analog and digital signals that control the system.
### Components required
- Acquisition workstation (Windows 10, x64)
- Latest [DAQmx drivers](https://www.ni.com/en-us/support/downloads/drivers/download.ni-daqmx.html) installed.
- NI PXIe-1073 Chassis
- NI PCIe-8361 interface card
- NI PXI-6733 analog output module
- NI BNC-2110 connector block
- SH68-68-EPM Shielded Cable, 68 D-Type to 68 D-Type

### Connecting the components
1. Insert **PXI-6733** module into slot of **PXIe-1073**. 

:warning: Use one of the slots that have **H** on them (Hybrid, #4, 5, 6), otherwise the module will not be recognized. 
The PXI**e** is a newer version of PXI platform, but it is not always backward compatible, so **PXI-6733** module must be inserted into *hybrid* slot.

![PXIe slots](images/snapshots/pxie-1073_pxi-6733.jpg)

TODO: Photo of all things connected

2. Insert the **PCIe-8361** card into a free slot of your workstation motheboard. 

:warning: Power off the computer before card installation.

3. Connect the **PXIe-1073** chassis to the **PCIe-8361** inserted in workstation using the cable provided.

4. Connect the **BNC-2110** block to the **PXI-6733** module using the **SH68-68-EPM** cable.

5. Power up the **PXIe-1073** chassis, then the workstation.

6. Open **NI MAX** software and check **Devices**. You should see **PXIe-1073** chassis and the **PXI-6733** in the drop-down menu. 

7. In necessary, change the label of the **PXI-6733** module by double-clicking on its label field. 
This name will be used in the *mesoSPIM/config/my_config.py* file of mesoSPIM control software.

TODO: Screenshot of NI MAX



