# Arduino Binary Calculator

An Arduino binary calculator with a Python/Tkinter desktop interface connected
through Wokwi's RFC2217 serial bridge.

Developed by **Sara Ghazavi** for **Computer Language and Structure**, Sharif
University of Technology — **Winter 1403**.

## Features

- Binary arithmetic with addition, subtraction, multiplication and division.
- Parentheses, delete and clear controls.
- Arduino Uno firmware with push-button input and a 16×2 I2C LCD.
- A Tkinter interface that sends button presses and displays serial responses.

## Repository map

| Path | Purpose |
| --- | --- |
| `app.py` | Python desktop interface and RFC2217 connection |
| `calculator.png` | Icon loaded by the desktop application |
| `sketch/sketch.ino` | Arduino source |
| `diagram.json`, `libraries.txt` | Wokwi circuit and Arduino library list |
| `wokwi.toml` | Simulator configuration and local serial-server port |
| `sketch.ino.hex`, `sketch.ino.elf` | Committed firmware inputs used by Wokwi |
| `wokwi-project.txt` | Original online-project reference |
| `requirements.txt` | Python package dependency |
| `docs/` | Setup, simulation and file-preservation notes |

## Run the project

1. Follow [setup and simulation](docs/setup.md) to start Wokwi with the committed
   firmware.
2. Create a Python environment, install `requirements.txt`, and check Tkinter as
   described in that guide.
3. From the repository root, with the simulator already running, start:

   ```sh
   python app.py
   ```

The application expects `rfc2217://localhost:4000` at 9600 baud and loads its icon
relative to the working directory. Running it from the root preserves those
existing assumptions.

## Documentation

- [Setup and troubleshooting](docs/setup.md)
- [Wokwi files and repository hygiene](docs/repository.md)
- [Original online project](https://wokwi.com/projects/421035911289517057)

Firmware, simulator configuration, wiring, desktop code and project assets keep
their existing paths. The firmware files are intentional project inputs and
remain tracked in Git.
