# Forest Fire Detection System

Early forest fire detection w/ cheap battery powered sensor nodes talking over LoRa & a desktop dashboard 2 watch the whole forest on a map. Written 4 a hackathon.

```
 nodes STM32 / ESP32                          PC
 flame, smoke, temp, mic, GPS
        │ LoRa 433 MHz, flooding mesh
        ▼
   node ──► node ──► Waveshare USB-TO-LoRa dongle ──► tools/receiver.py
                                                          ┆ not connected yet
                                                    desktop app, hex map + REST API
```

This repo only glues the two parts together, the code lives in the submodules.

| Submodule | What it is |
|---|---|
| [`forest_fire_detection_embedded_app/`](forest_fire_detection_embedded_app) | Firmware of the sensor nodes, STM32L412 & ESP32-S3, both talk the same mesh. Uses PortaLoRa, MeshLib, DS18B20Lib & BatteryLib as submodules |
| [`forest_fire_detection_desktop_app/`](forest_fire_detection_desktop_app) | Dashboard, hexagonal map of the forest w/ status of every zone, Python stdlib REST API & plain JS frontend |

## Cloning

```
git clone --recurse-submodules git@github.com:Krzysiek-Mistrz/forest_fire_detection_system.git
```

or `git submodule update --init --recursive` in an existing clone, the embedded app has its own submodules.

## Quick start

- nodes -> build & flash 4m the [embedded app readme](forest_fire_detection_embedded_app/README.md), every node needs a different `OWN_ID`
- PC -> `python tools/receiver.py` in the embedded app prints what the nodes send
- dashboard -> `py server.py` in the desktop app & open <http://localhost:8000>, see its [readme](forest_fire_detection_desktop_app/README.md)

## Status

Hackathon project. The nodes work & send measurements, positions & forward each others msgs. The dashboard runs on demo data, there is no bridge yet between the dongle & the REST API of the desktop app, so zones dont update from real nodes by themselves. Next step = a script reading the dongle & POSTing 2 `/api/zones`.

## License

Built w/ ❤️ using C, Py & JS. Krzychu_Mistrz @ 2026 & See [LICENSE](LICENSE) 4 this prj.
See also the licenses of the submodules 4 their respective parts.
#Special shoutout 2 [@FILIP-ISKRA](https://github.com/FILIP-ISKRA) & [@konpferd](https://github.com/konpferd) & [@Gajewskii](https://github.com/Gajewskii) 4 their contributions 2 the hackathon project!