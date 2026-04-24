# Python C2 Framework

A lightweight Command & Control framework built in Python as a learning project. Supports multiple simultaneous sessions, cross-platform implants (Linux and Windows), and on-the-fly payload generation.

---

![demo](assets/c2_basic_showcase.gif)

---

## Architecture

```
┌─────────────────┐         TCP          ┌──────────────────┐
│   sockserver.py │ ◄────────────────── │  linplant.py     │  (Linux target)
│   (operator)    │                      └──────────────────┘
│                 │         TCP          ┌──────────────────┐
│                 │ ◄────────────────── │  winplant.py     │  (Windows target, Python)
│                 │                      └──────────────────┘
│                 │         TCP          ┌──────────────────┐
│                 │ ◄────────────────── │  psplant.ps1     │  (Windows target, PowerShell)
└─────────────────┘                      └──────────────────┘
```

- **sockserver.py** — Operator-side server. Manages incoming sessions, interactive shell access, and payload generation.
- **linplant.py** — Linux implant template. Connects back to the C2, executes commands, handles `cd` natively.
- **winplant.py** — Windows implant template. Same as above, with Windows-specific admin detection via `ctypes`.
- **psplant.ps1** — Windows PowerShell implant template. No Python dependency on the target. Generated output is obfuscated to evade signature detection.

---

## Usage

### Start the server

```bash
# With CLI args (auto-starts listener)
python sockserver.py <IP> <PORT>

# Interactive mode
python sockserver.py
```

### Server commands

| Command | Description |
|---|---|
| `listeners -g` | Start a new listener (prompts for IP and port) |
| `sessions -l` | List all active sessions |
| `sessions -i <n>` | Interact with session number `n` |
| `sessions -k <n>` | Kill session number `n` |
| `sessions -K` | Kill all sessions |
| `sessions -p` | Probe all sessions, automatically remove dead ones |
| `winplant py` | Generate a Windows Python implant |
| `linplant py` | Generate a Linux Python implant |
| `psplant` | Generate an obfuscated Windows PowerShell implant (.ps1) |

### Session commands

| Command | Description |
|---|---|
| `<any shell command>` | Executed on the target |
| `cd <path>` | Change directory on the target |
| `background` / `bg` | Background the session |
| `exit` | Terminate the session |

### Payload generation

The server copies the implant templates (`linplant.py` / `winplant.py` / `psplant.ps1`), replaces the `INPUT_IP_HERE` and `INPUT_PORT_HERE` placeholders with the active listener's IP and port, and saves the output with a randomized filename.

The `psplant` generator also applies two obfuscation passes before writing the file:
- **Variable/function renaming** — all variables and user-defined functions are replaced with a single random character repeated 14–24 times (e.g. `$stream` → `$kkkkkkkkkkkkkkkkkk`). Low-entropy names avoid triggering entropy-based detection. Every generation produces a unique set of names.
- **Quote interruption** — inserts empty `''` or `""` into PS built-in cmdlet names (e.g. `Start-Sleep` → `St''art-Sle""ep`). PowerShell strips these at parse time. Each generation randomises position and quote style.

![obfuscation](assets/c2_ps_obfuscation.gif)

---

## Installation

```bash
pip install -r requirements.txt
```

**Dependency:** `prettytable` (session table display)

---

## Notes

- Built and tested on Python 3.11
- Command output is framed with a null-byte delimiter so large responses (e.g. `ip a`, `ps aux`) are received in full regardless of size
- Implants print debug output to stdout — intended for lab use, not stealth

---

*Built as a learning project while studying Python and offensive security fundamentals.*
