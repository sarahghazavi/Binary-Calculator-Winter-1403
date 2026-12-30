# Setup and simulation

[Repository overview](../README.md) · [File-preservation notes](repository.md)

Run the commands below from the repository root. Start the simulator before
launching `app.py`, because the existing application connects to the serial
server immediately on startup.

## 1. Start Wokwi

1. Install and activate [Wokwi for VS Code](https://docs.wokwi.com/vscode/getting-started)
   according to its setup guide.
2. Open the **repository folder** in VS Code, so `wokwi.toml` and `diagram.json`
   are at the workspace root.
3. Open the command palette and select **Wokwi: Start Simulator**.
4. Leave the simulation running while using the Python interface.

The existing configuration selects the committed `sketch.ino.hex` firmware and
`sketch.ino.elf` symbols and exposes an RFC2217 server on port **4000**. A firmware
rebuild is not required merely to inspect the existing simulation snapshot.
See the [file notes](repository.md) before replacing any firmware or wiring.

## 2. Prepare Python

Use Python 3 with Tcl/Tk support. Create a local virtual environment:

```sh
python3 -m venv .venv
```

Activate it on macOS/Linux:

```sh
source .venv/bin/activate
```

Or in Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Then install the one external Python package:

```sh
python -m pip install -r requirements.txt
python -m tkinter
```

The last command opens a Tk demonstration window. Close it before proceeding.
`tkinter` comes from the Python installation and its Tcl/Tk support; it is not a
dependency to install with pip. If that check fails, use the Python distributor's
instructions for enabling Tk. See the [official Tkinter documentation](https://docs.python.org/3/library/tkinter.html).

The [pySerial](https://pypi.org/project/pyserial/) package is pinned in
`requirements.txt`. `time` and `tkinter` are supplied by Python.

## 3. Start the desktop interface

With Wokwi running and the environment activated:

```sh
python app.py
```

Keep the current directory at the repository root: `app.py` loads
`calculator.png` by its existing relative path. The Python and Arduino code both
use **9600 baud**. The serial URL is `rfc2217://localhost:4000`, matching
`rfc2217ServerPort` in `wokwi.toml`.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Connection refused on startup | Start the Wokwi simulation first and check local port 4000 |
| Missing `serial` module | Activate the intended environment and install `requirements.txt` |
| Missing Tk support | Run `python -m tkinter` and follow the Python distributor's Tk instructions |
| Missing `calculator.png` | Launch from the repository root |
| Simulator cannot find firmware | Restore the two root-level firmware files named in `wokwi.toml` |

The generic GCC task in `.vscode/tasks.json` is retained from the original
repository. It is not the documented Arduino firmware-build process. No firmware
or GUI behavior was changed as part of this repository cleanup.
