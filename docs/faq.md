# FAQ

### What is LearnSCADA Sim?

A Modbus TCP device simulator that runs on your own Windows PC or Docker host, fully offline. It runs up to 20
simulated devices at once, each on its own TCP port, each built from a register map. You point an HMI, SCADA system,
PLC or test script at it in place of real meters, drives and controllers.

### Is it free?

Yes, to download and use, with no time limit, no account and no activation. The free version is read-only: clients
can read every register, and Modbus writes are refused with exception 01 (illegal function). A one-time license
file turns writes on. See https://learnscada.com/learnscada-sim for the price.

### Is it open source?

No. It's proprietary software that's free to download and run (see [LICENSE](../LICENSE)). This repository holds the
releases, documentation and example maps; the simulator's source code is not published.

### Does it need the internet?

No. Once downloaded it runs air-gapped: no account, no license server, no phone-home. A license is a signed file
checked offline.

### What does it simulate?

- Modbus TCP servers (slaves): coils, discrete inputs, input registers and holding registers, addresses 0-65535, up
  to 10,000 registers per device.
- Data types bool, int16, uint16, int32, uint32 and float32, with scaling and big or little word order.
- Values that hold, drift, swing, ramp, count, toggle or follow an expression over other registers (see
  [register-maps.md](register-maps.md#behaviors)).

### What doesn't it do?

- **No Modbus RTU or ASCII over serial.** TCP only.
- **No PLC logic.** It answers as a device's Modbus interface. It doesn't run ladder logic, though expressions can
  imitate simple device behavior (a drive ramping to its reference, a pump cycling on level).
- **No 64-bit, string or date/time registers.** The converter leaves them out and tells you how many.
- **No unit ID separation.** Each device answers every unit ID on its own port. Several devices behind one port by
  unit ID (gateway style) isn't supported.
- **No device-specific quirks** such as exception responses for registers that exist but are busy, timing limits,
  or non-standard function codes.

### How is that different from testing with the real device?

A simulator models a device's documented interface only. It's very good for building and checking screens, tag
paths, scaling, alarms and data flow before the hardware arrives or when you can't touch it. It isn't a substitute
for commissioning against the real device: real devices have firmware behavior, timing, wiring and network problems a
simulator won't show.

### How many devices can it run?

Up to 20 at once, each on its own port. The Default device is on 502; new devices get ports from 5020 upward unless
you choose others.

### Where do register maps come from?

From the device manual. Load a CSV, JSON or PLCSIM workbook, or let the hub convert the manual (PDF, Word, text or
the vendor's Excel list) on a best-effort basis. Ready-made maps to start from are in [examples/](../examples/).

### Can I use it with something other than Ignition?

Yes. Any Modbus TCP client works: other SCADA and HMI packages, PLCs acting as Modbus clients, Node-RED, Python
(pymodbus), mbpoll. The Ignition UDT is an extra.

### Is it safe to leave running on a network?

Keep the hub on your workbench network. There's no sign-in by default, so anyone who can reach port 8080 can add and
delete devices. Set `LSS_LOGIN=1` to require an admin password.

### Where do I report a problem?

Open an issue in this repository (see [CONTRIBUTING.md](../CONTRIBUTING.md)). The hub's **Diagnostic bundle**
button downloads a zip with versions, settings, logs and conversion details (no passwords or keys) to attach.
