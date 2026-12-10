<!--
Docker Hub overview for learnscada/learnscadasim. Paste everything below this comment into the repository's
Overview on hub.docker.com (Docker Hub limits the overview to 25,000 characters). This page only makes sense once
the image is pushed there: today the image ships as a tarball inside the Releases zip (docker load), and the
compose.yaml in that zip names it learnscada/learnscadasim:<version>.
Image name, tags and the docker run line below assume that name; change them if the Hub repository differs.
-->

# LearnSCADA Sim: free offline Modbus device simulator

**LearnSCADA Sim is a free, air-gapped Modbus TCP device simulator that runs up to 20 simulated devices at once, each
on its own port, built from their register maps.** Point an HMI, SCADA system, PLC or test script at it in place of
real meters, drives and controllers. The free version is read-only with no time limit; a one-time license adds Modbus
writes.

- Overview and license: https://learnscada.com/learnscada-sim
- Docs, example register maps, changelog and the Windows build: https://github.com/cbvance/learnscadasim-releases

## What it does

- Modbus TCP servers: coils, discrete inputs, input and holding registers (0-65535), bool to float32, scaling and word
  order. A Default device on port 502; more devices from port 5020 up.
- Devices from CSV/JSON register maps or PLCSIM workbooks, or converted (best effort) from a device manual (PDF,
  Word, text) or a vendor Excel list.
- Values that hold, drift, swing, ramp, count, toggle or follow an expression.
- An Ignition 8.1 UDT and a How to implement PDF for every device.
- A web hub on port 8080 with each device's dashboard, log and live decoded Modbus traffic.
- No internet, account, activation or phone-home.

Not supported: Modbus RTU/ASCII over serial, PLC logic, 64-bit and string registers.

## Run it

```bash
docker run -d --name learnscadasim --restart unless-stopped --init \
  --network host --cap-drop ALL --cap-add NET_BIND_SERVICE \
  -v lss-data:/data \
  -e LSS_PUBLIC_HOST=<this machine's name or IP> \
  learnscada/learnscadasim:0.1.7
```

Then open `http://<this machine>:8080`. Host networking lets new device ports work at once. On Docker Desktop without
host networking, publish `-p 8080:8080 -p 502:502 -p 5020-5039:5020-5039` instead and keep devices in that range.

The `compose.yaml` in the release zip does the same with `docker compose up -d`.

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `LSS_PUBLIC_HOST` | (empty) | This machine's name or IP, shown on the dashboards |
| `LSS_HOSTNAMES` | (empty) | Other names browsers use for it, comma-separated |
| `LSS_DEFAULT_PORT` | `502` | Port of the Default device, made on the first start (`0` for none) |
| `LSS_MAX_INSTANCES` | `20` | Most devices at once |
| `LSS_ALLOW_WRITES` | `1` | `0` keeps a licensed install read-only |
| `LSS_LOGIN` | `0` | `1` asks for an admin password (`LSS_ADMIN_PASSWORD`) |

Devices, workbooks and the license live in the `/data` volume, so updating the image keeps them.

## Free and licensed

Free: everything except Modbus writes, which are refused with exception 01. Licensed: writes on. One license covers
one bench and works with later versions. https://learnscada.com/learnscada-sim

There's no sign-in by default: keep it on your workbench network, or set `LSS_LOGIN=1`.

LearnSCADA Sim is proprietary software, free to download and run, not open source.
