# Windows Forensic Snapshot Tool

`winresourcesnapshotproj.py` collects a point-in-time forensic snapshot of a
Windows system by combining several system and forensic libraries into one
Python script. Each data source is captured by its own function, then
aggregated into a single dictionary for output.

## What it captures

| Function | What it collects |
|---|---|
| `get_user_info()` | Current username, hostname, and logged-in users |
| `get_memory_snapshot()` | Virtual memory and swap memory usage |
| `get_process_snapshot()` | Running processes (PID, name, CPU%, memory info) |
| `get_network_snapshot()` | Network interfaces and active connections |
| `get_disk_snapshot()` | SMART data per disk (via `pySMART`) |
| `get_partition_snapshot()` | Disk partitions and usage, with per-device error handling |
| `capture_network_packets()` | A short live packet capture on Wi-Fi (via `pyshark`) |
| `take_screenshot()` | A timestamped screenshot for evidence capture (via `mss`) |
| `get_outlook_emails()` | Subject/sender/timestamp of the 5 most recent Outlook inbox emails |
| `get_registry_keys()` | Values under common autorun and services registry keys |
| `get_browser_history()` | Browser history entries (via `browser_history`) |
| `get_user_files()` | File listing under the user's Documents and Pictures folders |

All of these are aggregated by `collect_forensic_snapshot()`, which adds a
timestamp and returns everything as one dictionary. Running the script
directly (`python winresourcesnapshotproj.py`) prints the full snapshot.

## Libraries used

`psutil`, `socket`, `getpass`, `pySMART`, `scapy`, `pyshark`, `mss`,
`winreg`, `win32com.client`, `browser_history`, `pytsk3`, `dfvfs`, `plaso`,
`usbrip`, `hachoir`, `yara`, `pyclamd`, `reportlab`

Several of these (`pytsk3`, `dfvfs`, `plaso`, `yara`) are established
open-source forensic/DFIR tools — importing them here reflects familiarity
with the broader forensic tooling ecosystem, even in functions not yet
fully built out.

## Notes

- This is a **Windows-only** script — it relies on `winreg` and
  `win32com.client`, which aren't available on Linux/macOS.
- Several functions (Outlook, registry, packet capture) are wrapped in
  try/except blocks and degrade gracefully if the expected environment
  (e.g. Outlook installed, admin privileges) isn't present.
- Intended for use in authorized environments only — a personal machine,
  a lab VM, or a system with explicit permission to test/analyze.