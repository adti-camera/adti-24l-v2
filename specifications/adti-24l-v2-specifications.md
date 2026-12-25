# ADTi 24L V2 specifications

[Documentation home](../README.md) ·
[Flight controller connection guide](../guides/flight-controller-connection.md)

Source: official product page [https://www.adti.camera/products/adti-24mp-24l-v2-surveyor-lite-drone-mapping-cameras](https://www.adti.camera/products/adti-24mp-24l-v2-surveyor-lite-drone-mapping-cameras) (accessed 2026-12-24).
Values are reproduced from that page; anything not stated there is
marked "Not specified" rather than inferred.

| Item | Value |
| --- | --- |
| Sensor | Sony CMOS, APS-C, 24.3 effective megapixels |
| Sensor size | 23.50 × 15.60 mm (366.6 mm²) |
| Pixel pitch | 3.92 µm (approx.) |
| Focal length multiplier | 1.5x |
| Aspect ratio | 3:2 |
| Color filter / AA filter | RGBG / Fixed |
| Color depth | 23.8 bits |
| Maximum effective ISO | 1,347 |
| Image resolutions | 6000 × 4000 (24.0 MP, 3:2); 6000 × 3376 (20.3 MP, 16:9); 4240 × 2832 (12.0 MP); 4240 × 2400 (10.2 MP); 3008 × 2000 (6.0 MP); 3008 × 1688 (5.1 MP); plus panorama/other modes listed on the product page |
| Image file format | JPEG, RAW, RAW+JPEG |
| Continuous shooting | 4.0 frames/second |
| Recommended shutter interval | 1.0 s per capture |
| Video | 1920×1080 (60p/60i/30p/24p); 1440×1080 (30p); 640×480 (30p); XAVC S / AVCHD 2.0 / MP4 |
| HD video out | Yes, HDMI |
| Lens mount | Sony E |
| Focus | Auto focus and manual focus; normal focus range 25 cm to infinity |
| Lens options / focal lengths | Not specified on the product page |
| Display | 2 inch mini touch screen (detached display, 5 V DC) |
| Housing / cooling | ABS injection molded case; upgraded active cooling fan |
| Camera size | 7.7 × 6.2 × 3.8 cm |
| Camera weight | 122 g |
| Package size / weight | 30 × 20 × 15 cm / 500 g |
| Power | 10–25 V DC (LiPo or Li-ion) |
| Operating temperature | −10 to 40 °C |
| Trigger interface | Not specified in detail on the product page — confirm wiring/pins in the user manual |
| Geotagging / POS | Not specified on the product page — confirm whether an external POS&CTRL module is required |
| MAVLink / SDK | ADTi SDK camera control system; page states compatibility with AirPixel for PIX4 and ArduPilot MAVLink |

## To confirm

- Trigger wiring/pins, geotagging/POS requirement, lens options, QGC/RTSP support and Camera Assistant support are not specified on the page; 'PIX4' wording on the page is reproduced as-is and should be confirmed (PX4?).
