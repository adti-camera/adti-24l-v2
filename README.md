# ADTi 24L V2 Mapping Camera

The ADTi 24L V2 is described by ADTi as the third generation of its 24MP APS-C drone/UAV mapping cameras. It has the ADTi SDK camera control system, stated as compatible with AirPixel for PIX4 and ArduPilot MAVLink, plus an upgraded active cooling fan that is more efficient and lower-power than the 24L V1 cooling system, in an ABS injection-molded case.

Official product page: [https://www.adti.camera/products/adti-24mp-24l-v2-surveyor-lite-drone-mapping-cameras](https://www.adti.camera/products/adti-24mp-24l-v2-surveyor-lite-drone-mapping-cameras)

> This documentation set is prepared from the official ADTi product
> page above. Anything the page does not state is marked as not
> specified / to confirm in the specifications — verify against your
> unit's user manual before integration or flight.

## Highlights

- 24MP APS-C Sony CMOS sensor
- ADTi SDK camera control system; stated compatible with AirPixel for PIX4 and ArduPilot MAVLink
- Upgraded active cooling fan (more efficient, lower power than 24L V1)
- Lightweight 122 g body, 77 × 62 × 38.7 mm
- ABS injection-molded case; 2 inch mini touch screen
- JPEG / RAW / RAW+JPEG stills; HDMI HD video output

## Power

10–25 V DC (LiPo or Li-ion). Avoid noisy, unregulated wall AC-DC adapters; use a clean
supply or the aircraft power system. Recommended shutter interval:
1.0 s per capture.

## Geotagging

The official page does not specify the geotagging workflow or whether an external POS&CTRL module is required for the 24L V2. Confirm with ADTi before assuming real-time EXIF geotagging.

## Trigger and parameter settings

- PWM triggering via an ADTi PWM module
- GPIO triggering directly from the flight controller
- No MAVLink serial triggering

Set parameters with the buttons on the ADTi control screen.

## Documentation

- [Specifications](specifications/adti-24l-v2-specifications.md)
- [Flight controller connection and parameters (ArduPilot / PX4)](guides/flight-controller-connection.md)
- [QGroundControl guide](guides/qgroundcontrol.md)
- [Mission Planner guide](guides/mission-planner.md)
- [Camera Assistant software](software/README.md)
- [Documentation history](CHANGELOG.md)

## Notes

- Trigger wiring/pins, geotagging/POS requirement, lens options, QGC/RTSP support and Camera Assistant support are not specified on the page; 'PIX4' wording on the page is reproduced as-is and should be confirmed (PX4?).
