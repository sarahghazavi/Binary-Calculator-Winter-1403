# Wokwi files and repository hygiene

[Repository overview](../README.md) · [Setup](setup.md)

## Files that stay in Git

| File | Role |
| --- | --- |
| `sketch/sketch.ino` | Arduino firmware source |
| `sketch.ino.hex` | Firmware selected by `wokwi.toml` |
| `sketch.ino.elf` | ELF input selected by `wokwi.toml` |
| `wokwi.toml` | Firmware paths and RFC2217 port |
| `diagram.json` | Arduino Uno, LCD, buttons and wiring |
| `libraries.txt` | LiquidCrystal I2C, ArduinoQueue and SimpleStack library list |
| `wokwi-project.txt` | Original project URL |
| `app.py`, `calculator.png` | Desktop interface and its required icon |
| `.vscode/tasks.json` | Existing editor task, retained unchanged |

Wokwi resolves firmware paths relative to `wokwi.toml`, as documented in its
[project-configuration reference](https://docs.wokwi.com/vscode/project-config).
The root-level `.hex` and `.elf` files are therefore intentional runtime inputs,
not files to delete during cleanup. `.gitignore` does not exclude them.

## Updating firmware later

The existing firmware snapshot was retained byte-for-byte; it was not rebuilt
or certified as matching a new compilation during this documentation change.
If the Arduino source is changed later, rebuild for the board and libraries
described by the project, then deliberately update both committed firmware
files at their existing paths. Check the simulator before publishing those
separate functional changes. Source and firmware updates should be reviewed
together.

## Files that stay local

The ignore rules cover Python virtual environments, bytecode, local environment
files, logs, operating-system metadata and temporary build directories. They do
not remove or move project inputs. Keep the existing root layout when following
the setup guide because both the simulator configuration and desktop icon use
relative paths.
