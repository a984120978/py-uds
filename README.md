# py-uds-demo

## Overview

`py-uds-demo` is a Python package for learning and practicing the Unified Diagnostic Services (UDS) protocol (ISO 14229). It ships a UDS simulator with CLI, GUI, and Web interfaces so you can send diagnostic requests and inspect responses interactively.

### Features

- UDS protocol simulation (ISO 14229)
- Multiple interfaces: CLI, GUI (DearPyGui), Web (NiceGUI), and REST API (FastAPI)
- Diagnostic session management, data transmission, input/output control, routine control, and more
- Extensible, modular codebase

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
