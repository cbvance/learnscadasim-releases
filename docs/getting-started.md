# Getting started

This walks you from download to reading a live register from a simulated drive in about ten minutes.

## 1. Download

From [Releases](../../../releases/latest), take the zip for your platform:

| File | For |
|---|---|
| `learnscadasim-<version>-windows-x64.zip` | Windows 10/11 64-bit. Portable, no install, no admin rights. |
| `learnscadasim-<version>.zip` | Linux with Docker (the image tarball, `compose.yaml`, `INSTALL.txt`, PDFs). |

Each has a `.sha256` file next to it if you want to check the download.

## 2. Start the hub

**Windows**

1. Right-click the zip, choose **Extract All**.
2. Double-click **Start LearnSCADASim.bat**. A console window opens and the hub opens in your browser at
   http://localhost:8080/.
3. Only if other PCs, HMIs or SCADA servers will connect: run **Allow through Windows Firewall.bat** as
   administrator.

Your devices and license are stored in `%LOCALAPPDATA%\LearnSCADASim`, not in the folder, so you can replace the
folder with a newer version later.

**Linux (Docker)**

```bash
unzip learnscadasim-0.1.7.zip -d learnscadasim && cd learnscadasim
sha256sum -c SHA256SUMS
docker load -i learnscadasim-0.1.7.tar
docker compose up -d
```

Open `http://<this machine>:8080`. Put `LSS_PUBLIC_HOST=<this machine's name or IP>` in a `.env` file next to
`compose.yaml` so the dashboards show the right address. `INSTALL.txt` has the networking details (the compose file
uses host networking; on Docker Desktop without it, use the commented `ports:` block and ports 5020-5039).

The hub's **Serving on** box lists the IP addresses it answers on. Those are the addresses to point your client at.

## 3. Add a device from a register map

A **Default** device is already running on port 502. To add a variable frequency drive instead:

1. Download [`examples/vfd.csv`](../examples/vfd.csv) from this repository.
2. In the hub, under **Add devices**, choose the file. The row shows a name (`vfd`) and a suggested port (5020 or
   the next free one). Change either if you like.
3. Click to add it. The device starts, and its row offers its dashboard, workbook, Ignition UDT and log.

If the hub rejects the file, it lists each problem by row number. See [register-maps.md](register-maps.md).

## 4. Read a register

Any Modbus TCP client works. With [mbpoll](https://github.com/epsilonrt/mbpoll):

```bash
# DC bus voltage and drive temperature: input registers 30004-30005, one-based reference 4 and 5
mbpoll -m tcp -p 5020 -t 3 -r 4 -c 2 -1 <this machine>
```

You should see about 650 (volts) and about 350 (35.0 degC, the register holds value x 10). Both drift slowly
because the map gives them a `walk` behavior.

On Windows without mbpoll, open the device's dashboard from the hub: every register is listed with its live value.

## 5. Make it move

The VFD map ramps its output frequency up when `Run_Command` (coil 1) is on:

- **Licensed (read-write):** write coil 1 from your client: `mbpoll -m tcp -p 5020 -t 0 -r 1 <host> 1`, then read
  input register 1 (`-t 3 -r 1`) and watch it climb toward the speed reference (holding register 1, 45.0 Hz).
- **Free (read-only):** Modbus writes are refused with exception 01 (illegal function). You can still set
  `Run_Command` and `Speed_Reference` on the device's own dashboard in the hub and watch your client read the result.

## 6. Connect Ignition (optional)

Download the device's **UDT** from its row and follow [ignition-udt.md](ignition-udt.md).

## Next

- [Register map format](register-maps.md), with a worked example
- [Building a register map from a device manual](register-maps.md#building-a-map-from-a-device-manual)
- [FAQ](faq.md): what it does and doesn't do compared with real hardware
