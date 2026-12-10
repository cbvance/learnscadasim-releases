# Changelog

Release history of LearnSCADA Sim (LearnSCADASim). Downloads for every version are on the
[Releases](../../releases) page. Every license works with every later version.

## 0.1.7 (beta) - 2026-11-03

- Tidier device list: the boxes on the main page line up, and a device's buttons wrap onto a second line when needed,
  so a long workbook name no longer pushes the table past the page edge.

## 0.1.6 (beta) - 2026-11-03

- **Diagnostic bundle:** one button downloads a zip with versions, platform, settings, network addresses, license
  terms, each device's state and log, the hub's recent events, each conversion's options and result, and recent
  Modbus traffic. Passwords, keys and the license signature are never included.
- Clearer "Pages to read" when converting a PDF: leave it empty (or type the page count) to read the whole manual;
  if a page range finds no register table, the message says which pages were read.

## 0.1.5 (beta) - 2026-11-03

- Converting register maps works on real vendor maps (tested on power meter, drive and controller maps from several
  manufacturers): vendor Excel lists (`.xlsx`, `.xls`) read sheet by sheet; "only rows marked in column" for lists
  covering several models; PDF tables read throughout the manual, with message examples ignored and the register type
  taken from table titles; data types such as INT16U and INT32U read correctly. Text, date/time and 64-bit values are
  left out and counted.
- The full Modbus address range (0-65535) and up to 10,000 registers per device.
- **Tech note: preparing a register map** (PDF) and a CSV template, for maps the converter can't read fully.
- About shows the version as BETA.

## 0.1.4 - 2026-11-03

- **Convert a register map from a manual:** a PDF manual, Word `.docx` or text file (or CSV/JSON) becomes the
  simulator workbook, the Ignition 8.1 UDT and an instance, and a How to implement PDF. **Add as a device** starts it
  in one click; **Convert again** changes the address base, default register type or word order.
- A How to implement PDF for every device, filled in with its real IP address and port.
- User guide (PDF) on the hub page and in both downloads.
- About badge on every page: version, build and license.

## 0.1.3 - 2026-11-03

- **Serving on:** the device list shows which IP addresses the simulator answers on, with the network adapter, the
  hub's web link and the devices' Modbus ports. The hub also prints them when it starts.
- Update instructions in `INSTALL.txt` (Docker) and `README-Windows.txt` (Windows).
- Docker settings go in `.env` next to `compose.yaml`, so an update keeps them.

## 0.1.2 - 2026-11-03

- Accepts license files bought on learnscada.com. Everything else is the same as 0.1.1.

## 0.1.1 - 2026-11-03

First public release.

- **Device hub:** a Default sim on Modbus port 502. Add devices from PLCSIM workbooks or CSV/JSON register maps,
  several at once, each on any port, with start, stop, restart, its log and **Load workbook**. Crashed devices restart
  automatically.
- Downloads of each device's workbook and an Ignition 8.1 UDT.
- **Diagnostics:** live Modbus TCP traffic, decoded, with the bytes colored by field.
- **Traffic generator:** `tools/modbus_traffic.py` on Docker, `Traffic generator.bat` on Windows.
- **Offline licensing:** read-only until a signed license is installed. No activation and no phone-home.
- Docker (Linux) and Windows (portable, no Docker) downloads.
