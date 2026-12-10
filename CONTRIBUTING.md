# Contributing

LearnSCADA Sim's code isn't open source, but this repository is where its users share register maps and report
problems. Both help.

## Register maps

A ready-made map saves the next person from typing a manual's register table by hand. Maps for common device types
are especially welcome: drives, power meters, flow and level transmitters, analyzers, PLC I/O blocks, gas and water
utility RTUs.

To contribute one:

1. Build it in the [map format](docs/register-maps.md) (CSV or JSON) and check that it loads: add it as a device in
   the hub and read a few registers.
2. Add behaviors to the measured values (walk, sine, expr) so the device looks alive; leave setpoints `static`.
3. Put it in `examples/` with a lowercase, hyphenated name, and add one line to [`examples/README.md`](examples/README.md)
   saying what it models.
4. Open a pull request. Say which version of LearnSCADA Sim you loaded it in and, for a specific product, which manual
   or document revision the registers come from.

Only contribute maps you have the right to share, such as ones you built from a publicly available manual. Don't
include anything from a customer's project or a confidential document.

Not ready for a pull request? Open an issue with the device and a link to its public Modbus documentation, and say
which registers you'd use.

## Bug reports

Open an issue with:

- the version (the **About** badge in the hub) and platform (Windows or Docker, and the OS)
- what you did, what you expected and what happened
- the **Diagnostic bundle** from the hub's toolbar if you can (it never includes passwords, keys or the license
  signature), and the map file if a conversion or load went wrong

For a register map the converter read badly, attach the manual pages with the register table if you're allowed to
share them.

## Feature requests

Issues are welcome. What's planned and what isn't is up to LearnSCADA; Modbus RTU over serial, for example, is not in
the current releases.
