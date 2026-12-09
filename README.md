# LearnSCADA Sim: offline Modbus TCP device simulator (Windows and Docker)

**LearnSCADA Sim (LearnSCADASim) is a Modbus TCP device simulator that runs fully offline on Windows or in Docker
and simulates up to 20 Modbus devices at once, each on its own port, from nothing more than their register maps.**
It's free to download and use with no time limit: the free version is read-only, and a one-time license adds
Modbus writes.

Point your HMI, SCADA or test scripts at it to test screens and control logic before the real meters, drives and
PLCs exist, or when you can't touch them. It uses the same engine and dashboard as the online
[LearnSCADA PLC Simulator](https://learnscada.com/sim).

- Product page, free vs licensed, FAQ: **https://learnscada.com/learnscada-sim**
- Downloads: **[Releases](../../releases/latest)** (current version: 0.1.7, beta)
- User guide: the PDF is in both downloads and linked from the hub page once it's running

This repository holds the downloads and their documentation only. The simulator's source is not published here.

## What it simulates

- **Modbus TCP servers (slaves).** Each simulated device listens on its own TCP port. A Default device is already
  running on port 502.
- **Devices from their register maps.** Load a PLCSIM workbook or a CSV/JSON register map, or convert a vendor
  manual (PDF, Excel .xlsx/.xls, Word .docx or text) into one. Conversion is best effort, so check the result.
- **The full Modbus address range** (0-65535), up to 10,000 registers per device.

It does not simulate Modbus RTU or ASCII over serial lines, and it doesn't run PLC logic: it answers as the devices'
documented Modbus interface.

## Run it

Get the zip for your platform from [Releases](../../releases/latest).

**Windows 10/11 (64-bit), no Docker, no install, no admin rights:**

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

Then open `http://<this machine>:8080` and connect your Modbus client to `<this machine>:502`.
`INSTALL.txt` in the bundle covers networking and options; put settings such as `LSS_PUBLIC_HOST` in a `.env` file
next to `compose.yaml` so updates keep them.

**Quick check from any Modbus client**, for example [mbpoll](https://github.com/epsilonrt/mbpoll) reading ten
holding registers (the unit ID and addresses that answer depend on the device's register map):

```bash
mbpoll -m tcp -a 1 -r 1 -c 10 -1 <this machine>
```

## Features

- **Device hub in the browser** (port 8080): add, start, stop and restart devices, change ports, view logs, load
  new workbooks. A device that crashes restarts on its own.
- **Serving on:** the hub shows the IP addresses it answers on, so you know what to point SCADA at.
- **Register maps from manuals:** turn a device manual or vendor register list into a simulator workbook, an
  Ignition UDT and a "How to implement" PDF, then add the device in one click.
- **Ignition 8.1 UDT** generated for every device from its register map.
- **Live Modbus TCP diagnostics:** traffic from every device, decoded with tag names, with the frame bytes colored
  by field.
- **Traffic generator** (`modbus_traffic.py`) to keep a device busy while you watch it.
- **Diagnostic bundle:** one button downloads versions, settings, logs and conversion details (no passwords or
  keys) for a problem report.
- **Offline and air-gap friendly:** no account, no activation and no phone-home.

## Free (read-only) and licensed (read-write)

| | Free | Licensed |
|---|---|---|
| Simulated devices, register maps, conversion, UDTs, dashboards, diagnostics | Yes | Yes |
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

## Downloads

| File | For |
|---|---|
| `learnscadasim-<version>.zip` | **Linux with Docker.** The image tarball, `compose.yaml`, `INSTALL.txt`, the User Guide and Tech Note PDFs, and the traffic generator. |
| `learnscadasim-<version>-windows-x64.zip` | **Windows 10/11 (64-bit), no Docker.** A portable folder with its own Python and the PDFs. |
| `*.sha256` | Checksums for each zip. |

## Security

There's no sign-in by default, so keep the hub on your workbench network: anyone who can reach port 8080 can add
and delete devices. Set `LSS_LOGIN=1` to add an admin password.

## License

LearnSCADASim is proprietary software: free to download and run, not open source. See [LICENSE](LICENSE). To share
it, link to this repository's Releases page or to https://learnscada.com/learnscada-sim rather than re-hosting the
downloads.

A simulator models a device's documented interface only. It isn't a substitute for testing with the real device.

Made by Charles Vance at [LearnSCADA](https://learnscada.com), which also publishes
[Understanding Modbus](https://learnscada.com/books/understanding-modbus/) and a plain-English
[What is Modbus?](https://learnscada.com/what-is-modbus) guide.
