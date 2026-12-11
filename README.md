# KTM TPI Continental M3C XDF definitions

TunerPro XDF definition files for the Continental M3C ECU used on KTM / Husqvarna / GasGas TPI two-strokes.

## Which file fits which ECU

Look at the software number on the ECU or in the dump. The four digits after `EU` pick the file.

| Software number | Model years | Use this file |
| --- | --- | --- |
| KM555EU2125xxx, KM557EU2125xxx | 2021 and later | `KM557EU2125101_300_TPI_Enhanced_v0.1.0_Claude_fable_52_2026-12-09.xdf` |
| KM557EU2025001, KM557EU2025002 | 2020 | `KM557EU2025002_300_TPI_Enhanced_v0.1.0_Claude_fable_52_2026-12-09.xdf` |

`KM555` is the 250 and `KM557` is the 300.

The 2020 software has the scalars at 0xAE62 to 0xAFFF and from 0xB2AB onward one byte lower than the 2021+ software, which is why it needs its own file. Do not load the 2021+ file on a 2020 dump or the other way round.

## Cautions

- Items whose name is marked **inferred** were identified from the code and from comparing dumps. They have not been tested on a bike.
- Leave the retard map at 0x9DD8 and the cycle-skip maps alone. What triggers them has not been identified yet.
- Always keep an untouched copy of your original dump before you change anything.
- These files are provided as is. Changing ECU calibration can damage an engine. You use them at your own risk.

## What is not here

No ECU dumps or tune files are included. You need your own dump from your own ECU.

## Related

[OpenM3C](https://github.com/hardlinetek/OpenM3C) is the flasher for these ECUs.

## Version numbers

Release 0.1.0 is the same content as the internal development version v9. The change history inside each file's description still uses the internal v5 to v9 numbers.
