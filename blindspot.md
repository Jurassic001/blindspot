Homemade blind spot detector for my 4Runner
***
### Ideation
- A small ambidextrous (?) PCB with a radar sensor, ~~STM32~~, a very bright LED, power management
- Software that detects objects a certain (configurable) distance away and lights 

### Hardware
Custom PCB

**Radar**
Texas Instruments AWR1843ARBGALPQ1 radar, an all-in-one sensor with antennas in the package
- [Datasheet](https://www.ti.com/document-viewer/AWR1843AOP/datasheet)
- From Claude: So the axis along the RX row is your azimuth axis. To measure horizontal angle across the lane, which is what a blind-spot detector needs, mount the board so the **RX row is parallel to the road**, horizontal, with the TX column vertical. The radar looks straight out of the top of the package, perpendicular to the PCB.

**Power**
Looking at the LP87524JRNFRQ1, a Texas Instruments multiphase buck converter that steps 5 volts down into 4 different rails (1.0V, 1.2V 1.8V, 3.3V)
- [Datasheet](https://www.ti.com/document-viewer/LP87524J-Q1/datasheet)
- Slap a 12 V -> 5 V buck converter in between this and the car's input