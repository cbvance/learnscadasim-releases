# LearnSCADA Sim: free offline Modbus device simulator (Windows and Docker)

**LearnSCADA Sim is a free, air-gapped Modbus TCP device simulator for Windows and Docker that runs up to 20
simulated devices at once, each on its own port, built from nothing more than their register maps.** The free
version is read-only with no time limit; a one-time license adds Modbus writes.

It's for controls and SCADA engineers, integrators and students who need to build and test HMI and SCADA screens,
tag paths and data flow before the real meters, drives and PLCs exist, or when they can't touch them. It uses the
same engine and dashboard as the online [LearnSCADA PLC Simulator](https://learnscada.com/sim).

- Overview, free vs licensed, FAQ: **https://learnscada.com/learnscada-sim**
- Downloads: **[Releases](../../releases/latest)** (current version 0.1.7, beta) - [changelog](CHANGELOG.md) -
  Docker Hub: [learnscada/learnscadasim](https://hub.docker.com/r/learnscada/learnscadasim)
- Docs: [getting started](docs/getting-started.md) - [register map format](docs/register-maps.md) -
  [Ignition UDT export](docs/ignition-udt.md) - [FAQ](docs/faq.md)
- Ready-made device maps: [examples/](examples/) (a VFD, a power meter, a flow transmitter, a pump station)
- User guide (PDF): included in both downloads and linked from the hub page

LearnSCADA Sim is free to download and run but not open source: this repository holds the releases, documentation and
example maps, not the simulator's source code.

## What it simulates

- **Modbus TCP servers (slaves).** Each simulated device listens on its own TCP port. A Default device is already
  running on port 502; new devices get ports from 5020 up, or any port you choose.
- **Devices from their register maps.** Load a CSV or JSON register map or a PLCSIM workbook. Or give the hub the
  device's manual (PDF, Word `.docx`, text) or the vendor's Excel register list and it converts it, best effort.
- **Coils, discrete inputs, input and holding registers**, addresses 0-65535, up to 10,000 registers per device,
  types bool, int16, uint16, int32, uint32 and float32, with scaling and word order.
- **Values that move:** registers can hold, drift, swing, ramp, count, toggle, or follow an expression over other
  registers (a drive ramping to its speed reference, a pump cycling on tank level).

It does **not** simulate Modbus RTU or ASCII over serial, and it doesn't run PLC logic. See the [FAQ](docs/faq.md)
for what it does and doesn't do compared with real hardware.

## What sets it apart

- **Up to 20 devices at once** on one PC or Docker host, each on its own port, each with its own dashboard and log.
- **Load a device from a register map or workbook**, or convert one from the device's manual.
- **Ignition 8.1 UDT export:** every device gets a UDT generated from its map, bound to the right Modbus addresses,
  with units and scaling, plus a How to implement PDF.
- **Live Modbus diagnostics:** every request and response, decoded with tag names, frame bytes colored by field.
- **Air-gapped:** no internet, no account, no activation, no phone-home. The license is a file checked offline.

## Install and run

Get the zip for your platform from [Releases](../../releases/latest).

**Windows 10/11 (64-bit)** - no Docker, no install, no admin rights:

1. Right-click `learnscadasim-0.1.7-windows-x64.zip` and choose **Extract All**.
2. Double-click **Start LearnSCADASim.bat**. The hub opens at http://localhost:8080/.
3. To let other PCs, HMIs or SCADA servers connect, run **Allow through Windows Firewall.bat** as administrator.

**Linux with Docker:**

```bash
unzip learnscadasim-0.1.7.zip -d learnscadasim && cd learnscadasim
sha256sum -c SHA256SUMS
docker load -i learnscadasim-0.1.7.tar
docker compose up -d
```

Then open `http://<this machine>:8080`. `INSTALL.txt` in the bundle covers networking and options; put settings such
as `LSS_PUBLIC_HOST` in a `.env` file next to `compose.yaml` so updates keep them.

**Or pull it from Docker Hub** ([learnscada/learnscadasim](https://hub.docker.com/r/learnscada/learnscadasim), amd64):

```bash
docker run -d --name learnscadasim --restart unless-stopped --init   --network host --cap-drop ALL --cap-add NET_BIND_SERVICE   -v lss-data:/data -e LSS_PUBLIC_HOST=<this machine's name or IP>   learnscada/learnscadasim:0.1.7
```

Host networking lets new device ports work at once. On Docker Desktop without it, publish
`-p 8080:8080 -p 502:502 -p 5020-5039:5020-5039` instead and keep devices in that range.

## Quick start: one device, one register

1. Start the hub (above).
2. Download [`examples/vfd.csv`](examples/vfd.csv). In the hub, under **Add devices**, choose it and add it. It
   starts on port 5020 (or the next free port the hub suggests).
3. Read its DC bus voltage and temperature (input registers 30004-30005) from any Modbus TCP client, for example
   [mbpoll](https://github.com/epsilonrt/mbpoll):

   ```bash
   mbpoll -m tcp -p 5020 -t 3 -r 4 -c 2 -1 <this machine>
   ```

   You'll see about 650 (V) and about 350 (35.0 degC, stored x 10), drifting slowly.
4. Turn on `Run_Command` (coil 1) and watch `Output_Frequency` (input register 1) ramp to 45.0 Hz. Licensed, write
   the coil from your client; free, set it on the device's dashboard in the hub.

The full walkthrough, including connecting Ignition, is in [docs/getting-started.md](docs/getting-started.md).

## Free (read-only) and licensed (read-write)

| | Free | Licensed |
|---|---|---|
| Up to 20 devices, register maps, conversion, UDTs, dashboards, diagnostics | Yes | Yes |
| Modbus reads | Yes | Yes |
| Modbus writes | Refused (exception 01, illegal function) | Yes |
| Time limit | None | None (perpetual) |

A license is a file you install on the hub page. One license covers one bench, on Docker or Windows, and works with
every later version. Price and details: https://learnscada.com/learnscada-sim

## Updating an existing installation

Your devices, workbooks and license are kept outside the program, so an update keeps them.

**Linux (Docker):** update in the **same folder** as before (Docker keeps your data in a volume named after it):

```bash
docker compose cp learnscadasim:/data/license.lic ./license-backup.lic   # a spare copy of your license
unzip -o learnscadasim-0.1.7.zip -d .
sha256sum -c SHA256SUMS
docker load -i learnscadasim-0.1.7.tar
docker compose up -d
```

If you changed settings inside `compose.yaml`, move them to `.env` first: the update replaces `compose.yaml`.

**Windows:** close the LearnSCADASim window and rename the old folder. Extract the new zip in its place, copy over
your `settings.cmd` if you changed it, and start it. Run **Allow through Windows Firewall.bat** again if other PCs
connect. Your data in `%LOCALAPPDATA%\LearnSCADASim` is kept.

Full steps, including going back, are in `INSTALL.txt` and `README-Windows.txt`.

## Security

There's no sign-in by default, so keep the hub on your workbench network: anyone who can reach port 8080 can add and
delete devices. Set `LSS_LOGIN=1` to add an admin password.

## Contributing and support

Register maps for more device types and bug reports are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

LearnSCADA Sim is proprietary software: free to download and run, not open source. See [LICENSE](LICENSE). To share
it, link to this repository's Releases page or to https://learnscada.com/learnscada-sim rather than re-hosting the
downloads.

A simulator models a device's documented interface only. It isn't a substitute for testing with the real device.

Made by Charles Vance at [LearnSCADA](https://learnscada.com), which also publishes
[Understanding Modbus](https://learnscada.com/books/understanding-modbus/) and a plain-English
[What is Modbus?](https://learnscada.com/what-is-modbus) guide.
