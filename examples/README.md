# Example register maps

Ready-made device maps to load in LearnSCADA Sim (**Add devices** in the hub) or to copy as templates. Each one was
loaded and run in LearnSCADA Sim 0.1.7. They model generic devices, not any one manufacturer's product.

| File | What it models |
|---|---|
| [`vfd.csv`](vfd.csv) | A variable frequency drive: run command and speed reference in, output frequency that ramps to the reference, current, speed, DC bus and temperature out. |
| [`power-meter.csv`](power-meter.csv) | A three-phase power meter with float32 voltages, currents and frequency, computed total power, and an energy counter you can reset. |
| [`flow-transmitter.json`](flow-transmitter.json) | A magnetic flow transmitter in JSON: flow rate that swings over two minutes, a totalizer, temperature, and an empty-pipe flag. |
| [`pump-station.csv`](pump-station.csv) | A wet well with one pump: level rises with the inlet open, the pump starts at the high setpoint and stops at the low one, with a start counter. Uses the Table and offset style. |

In the free (read-only) version, Modbus writes are refused, so to try the commands and setpoints (Run_Command,
Pump_Auto, setpoints) change them on the device's own dashboard in the hub.

Want a map for another kind of device? See [CONTRIBUTING.md](../CONTRIBUTING.md).
