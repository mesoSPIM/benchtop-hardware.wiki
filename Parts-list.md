# Parts list (bill of materials)
Recommended [parts list](https://github.com/mesoSPIM/benchtop-hardware/blob/main/Benchtop-2024(default-version)/parts-list/Benchtop-partslist-latest.xlsx) is available for download. However, this is not exhaustive list, and does not cover all available options and modifications, because the project is actively evolving. 

:warning: Depending on vendor, lead time can be up to 3-6 months.

# Selecting acquisition workstation
Some older workstations cannot handle the Benchtop mesoSPIM data acquisition fast enough, due to increase in image size compared to the old mesoSPIM (from 4 to 10-15 GB per image). Below is a list of CPUs that were confirmed to work well under the mesoSPIM load, along with the cameras used. Each system has 128 GB (DDR4 RAM) and Windows 10/11 OS.

| CPU  | Camera | Host Facility |
|------|--------|----------------|
| Intel Core i9-9900K   |  Iris 15 (15 MP), at 3.3 FPS     |    HIFO/UZH            |
| Intel Xeon W3-2435 | Iris 15 | ZMB/UZH |
|  Intel Xeon W-2145    |  Hamamatsu Orca Lightning (15 MP), at 5 FPS |   ZMB/UZH             |
|   Intel Core i9-7960X   |  Teledyne Photometrics Kinetix (10 MP), at 4.3 FPS     |  CBI/Uni Pittsburgh       |
| Intel Core i9-12900K | Teledyne Photometrics Prime BSI (4.2 MP) |  CBI/Uni Pittsburgh       |
| Intel Core i7-12700K | Teledyne Photometrics Prime BSI Express (4.2 MP) |  CBI/Uni Pittsburgh       |

Older CPUs that are too slow for mesoSPIM with Iris 15 camera: Intel Xeon E5-2630 v3.
