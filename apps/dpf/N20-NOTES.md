# N20 petrol support (fork notes)

This fork adds support for the **BMW N20** petrol engine (2.0 turbo, e.g. F10 528i), which the upstream
project does not cover — upstream targets the diesel DDE engines B47/N47/N57/B57 only.

## Approach: standard OBD-II PIDs

The diesel `dids.cfg` reads DDE-specific identifiers that a petrol DME (Bosch MEVD17.2) does not answer.
Instead we read the **standard OBD-II mode-01 PIDs**, which every BMW DME mirrors at DID `0xF4<PID>`
(OBD PID `0C` → DID `F40C`). They are asked with `22 F4xx` to the engine ECU at `0x12` — identical transport
to the diesel DIDs — so **no reader/C++ change is needed**; only the config file changes.

Config: [`dids.n20.cfg`](dids.n20.cfg). Deploy it as `dids.cfg` on an N20 car.

### Reading map (OBD PID → page value)

| Page value | OBD PID | DID | Formula (SAE J1979) | Unit shown |
|---|---|---|---|---|
| rpm | 0C | F40C | (256A+B)/4 | rpm |
| coolant | 05 | F405 | A−40 | °C |
| oil_temp | 5C | F45C | A−40 | °C |
| boost (manifold abs) | 0B | F40B | A kPa ×10 | hPa |
| air_mass (MAF) | 10 | F410 | (256A+B)/100 g/s ×3.6 | kg/h |
| intake_temp | 0F | F40F | A−40 | °C |
| ambient (baro) | 33 | F433 | A kPa ×10 | hPa |
| voltage | 42 | F442 | (256A+B)/1000 | V |
| outside_temp | 46 | F446 | A−40 | °C |

Everything diesel-specific (DPF soot/ash/regen, injection rail/corrections, AdBlue) and anything OBD does not
expose (oil pressure, battery current/SoC, turbo speed, boost target) is set to `off` and shows `--`.

## On-car validation (no build required)

The reader re-reads `dids.cfg` from `/var/opt/hmi/data/rw/Plugins/Dpf/` on the unit, so the petrol config can
be tested on an already-installed car by swapping the file:

```sh
# from this repo, over ENET (engine running or ignition on so the DME answers):
SSH="ssh -oKexAlgorithms=+diffie-hellman-group1-sha1 -oHostKeyAlgorithms=+ssh-rsa -c aes128-cbc -p 31 root@169.254.199.99"
SCP="scp -oKexAlgorithms=+diffie-hellman-group1-sha1 -oHostKeyAlgorithms=+ssh-rsa -c aes128-cbc -P 31"
D=/var/opt/hmi/data/rw/Plugins/Dpf

$SSH "cp $D/dids.cfg $D/dids.cfg.diesel.bak"      # back up the diesel config
$SCP apps/dpf/dids.n20.cfg root@169.254.199.99:$D/dids.cfg
# open the NBTmonitor app on the iDrive screen, then read which values went live:
$SSH "cat /fs/ram3/dpf-reader.log"
```

Revert with: `$SSH "cp $D/dids.cfg.diesel.bak $D/dids.cfg"`

Record which lines answer and which are refused — that tells us whether the N20 DME serves the `22 F4xx`
mirror, and is the basis for adding BMW-specific extras next.

## Next steps (after PIDs are confirmed)

1. Add an **N20 / petrol** engine option to the installer (`installer/core/app.js`, UI) that deploys
   `dids.n20.cfg` as `dids.cfg` and hides the DPF/injection pages.
2. Source BMW-specific MEVD17.2 identifiers for oil pressure, boost target, VANOS angles (from an N20 data
   description, or by live discovery on the car) to enrich the engine/turbo pages.
