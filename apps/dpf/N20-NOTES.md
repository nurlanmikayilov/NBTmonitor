# N20 petrol support (fork notes)

This fork adds support for the **BMW N20** petrol engine (2.0 turbo, e.g. F10 528i), which the upstream
project does not cover — upstream targets the diesel DDE engines B47/N47/N57/B57 only.

## What works on a real N20 F10 528i (MEVD17.2, warm idle)

| Value | DID | Scaling | Reading seen |
|---|---|---|---|
| rpm | 4807 | u16 x0.25 | 711 rpm |
| coolant | 5805 | u8 x0.75 - 48 | 106.5 C |
| oil_temp | 4402 | u16 x0.75 - 48 | 101 C (5822, u8 - 60, agrees) |
| oil_pressure | 586F | u16 x0.01 (tenths of bar) | 2.5 bar idle, 3 bar revved |

No identifier found yet for oil pressure target or oil level.

Gearbox oil temperature, clutch fill values, tyre pressures and cabin light also answered.

The OBD-II mirror (`22 F4xx`) is refused with NRC 0x31. `22 4000` answers with a block that holds rpm and
coolant (matching the values above) and probably intake temperature and air mass; using it needs a byte
offset field in the reader and a rebuild.

## Install

Copy `dids.n20.cfg` over `/var/opt/hmi/data/rw/Plugins/Dpf/dids.cfg` on the unit (keep a copy of the old file).
The reader loads it only when it starts: close the app for a few minutes or `slay nbt_dpf`.
