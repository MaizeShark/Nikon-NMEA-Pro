# Nikon-NMEA-Pro

A low power GPS receiver (with a few goodies) for Nikon cameras with an 10 pin connector, primarily for the Nikon D200.

[![View on KiCanvas](https://img.shields.io/badge/View_on-KiCanvas-2563eb?style=for-the-badge&logo=kicad&logoColor=white)](https://hut9.de/pcbs/nikon-nmea/)

<p align="center">
  <img src="https://raw.githubusercontent.com/MaizeShark/Nikon-NMEA-Pro/refs/heads/main/docs/front.png" alt="Nikon-NMEA-Pro PCB, front side" width="49%">
  <img src="https://raw.githubusercontent.com/MaizeShark/Nikon-NMEA-Pro/refs/heads/main/docs/back.png" alt="Nikon-NMEA-Pro PCB, back side" width="49%">
</p>
<p align="center"><em>Front (left) and back (right) of the PCB.</em></p>


A replacement for old, slow, battery hungry and expensive GPS receivers like the Nikon GP-1 or the Solmeta GMAX.  

Power consumption should be roughly 53 µA in sleep and about 22 mA while active.  

While the Nikon GP-1 still costs >100€ used and the Solmeta GMAX costing 260€ new, this unit cost me 133.19€ (17.41€ for the PCB and stencils and 115.78€ for components), tho that is mostly tariffs, without tariffs it would be 83.19€.  

The Board was designed for JLC04161H-3313 at JLCPCB  

### Connectors

**J6** is a TagConnect TC2030 which is needed for first flashing.  
**J4** is an optional connector to X-sync to capture the exact moment a photo got taken.  
**J2** is a USB C connector used for Programming and accessing the flash.  
**J1** is the connector for the 10 Pin cable (without the TX pin) for which i used an Nikon MC-35 cable.  


An Vibecoded Firmware and Companion Android App (Hardware was designed by me!) is available at https://vibeslop.hut9.de/MaizeShark/Nikon-GPS-fw


Licensed under CERN-OHL-S-2.0, see [LICENSE](LICENSE)
