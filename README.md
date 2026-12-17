# py-uds-demo

## Overview

`py-uds-demo` is an **offline UDS (ISO 14229) simulator for learning and practicing Unified Diagnostic Services**. You send a raw diagnostic request as hex bytes and the built-in server answers with a protocol-accurate positive or negative response (NRC) — no real ECU, CANoe, or vehicle hardware required. It is a sandbox for protocol study, training, and trying out diagnostic sequences.

How it works: `UdsClient.send_request()` sends bytes to `UdsServer.process_request()`, which dispatches on the Service ID (SID) to the matching service handler and returns a positive response or a negative response code. 🟢 marks positive responses, 🔴 marks negative ones, and every request/response pair is logged to `_temp/logs/uds_simulator.log`.

### Supported services

| Group | Services (SID) |
| --- | --- |
| Diagnostic and communication management | 0x10 DiagnosticSessionControl, 0x11 ECUReset, 0x27 SecurityAccess, 0x28 CommunicationControl, 0x3E TesterPresent, 0x83 AccessTimingParameter, 0x84 SecuredDataTransmission, 0x85 ControlDtcSetting, 0x86 ResponseOnEvent, 0x87 LinkControl |
| Data transmission | 0x22 ReadDataByIdentifier, 0x23 ReadMemoryByAddress, 0x24 ReadScalingDataByIdentifier, 0x2A ReadDataByPeriodicIdentifier, 0x2C DynamicallyDefineDataIdentifier, 0x2E WriteDataByIdentifier, 0x3D WriteMemoryByAddress |
| Stored data transmission | 0x14 ClearDiagnosticInformation, 0x19 ReadDtcInformation |
| Input/output control | 0x2F InputOutputControlByIdentifier |
| Routine control | 0x31 RoutineControl |
| Upload / download | 0x34 RequestDownload, 0x35 RequestUpload, 0x36 TransferData, 0x37 RequestTransferExit, 0x38 RequestFileTransfer |

## Requirements

- Python >= 3.10

## Installation

```bash
git clone https://github.com/a984120978/py-uds.git
cd py-uds
pip install -e .
```

Or with [uv](https://docs.astral.sh/uv/):

```bash
git clone https://github.com/a984120978/py-uds.git
cd py-uds
uv sync
```

## Usage

Run the simulator in the mode you need:

```bash
python -m py_uds_demo --mode cli   # CLI (default)
python -m py_uds_demo --mode gui   # DearPyGui desktop GUI
python -m py_uds_demo --mode web   # NiceGUI web interface
python -m py_uds_demo --mode api   # FastAPI server on 127.0.0.1:8000
```

Installed console scripts:

- `py-uds-demo` — dispatcher with `--mode`
- `py-uds-demo-cli` — CLI mode
- `py-uds-demo-gui` — GUI mode

In CLI mode, enter diagnostic requests in hex (for example `22 F1 87`). Type `help` or `help 10` for per-service help, and `exit` / `q` to quit.

## Documentation

- [Source manual](docs/source-manual.md)

## License

MIT — see [LICENSE](LICENSE).
