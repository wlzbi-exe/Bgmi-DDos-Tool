# Bgmi-DDos-Tool
BGMI Stress Test Tool – A multi-threaded network load generator that simulates UDP flooding and TCP connection attempts to evaluate server resilience. Features real‑time statistics, thread control, and domain resolution, intended for authorized security testing only.

```markdown
# BGMI Stress Test Tool

**⚠️ WARNING: This tool is for educational and security testing purposes only. Use it only on systems you own or have explicit permission to test. Unauthorized network attacks are illegal and unethical. The authors assume no liability for misuse.**

## Description

This is a multi-threaded network stress testing script that simulates high-volume UDP and TCP traffic to a target IP and port. It is designed to evaluate the robustness of network services under heavy load. The tool uses a combination of UDP packet flooding and TCP connection attempts to mimic diverse attack patterns.

The script is written in Python and features a live statistics dashboard built with the `rich` library.

## Features

- **Hybrid Attack**: Combines UDP flood (80%) and TCP connection attempts (20%) for varied impact.
- **Multi-threaded**: Configurable number of threads (default 200) to maximize traffic generation.
- **Live Stats**: Real-time display of sent packets, failed attempts, and errors.
- **Domain Resolution**: Supports both IP addresses and domain names (with protocol stripping).
- **Customizable Port**: Default port is `27015` (commonly used for game servers).
- **Cross-platform**: Works on Windows, Linux, and macOS.

## Requirements

- Python 3.6 or higher
- `rich` library (`pip install rich`)

## Installation

1. Clone or download the script file (e.g., `bgmi_stress.py`).
2. Install the required dependency:

```bash
pip install rich
```

Usage

Run the script from the terminal:

```bash
python bgmi_stress.py
```

You will be prompted to enter:

· Target: IP address or domain (e.g., 192.168.1.1 or example.com:8080 – port is optional but you can specify separately).
· Port: The target port number (default 27015).
· Threads: Number of concurrent threads (recommended 100-500 for mobile networks, 1000+ for PC/high-bandwidth connections).

Example

```
Enter IP & port :  192.168.1.100
Enter port (default 27015):  8080
Threads (100-500 for mobile, 1000+ for PC):  500
```

The attack will start immediately. The console will show a live dashboard:

```
          Target: 192.168.1.100:8080
          BGMI DDoS Stats
          ——————————
          • Sent   12345
          • Failed 12
          • Error  3
          ——————————
          BY @rejerks | WLZBI
```

Press Ctrl+C to stop the attack.

How It Works

· UDP Flood: Generates random-sized UDP packets (512–1400 bytes) and sends them to the target.
· TCP Connect: Attempts to establish TCP connections to the target port with a 1‑second timeout.
· Thread Distribution: 80% of threads perform UDP flooding; 20% perform TCP connections.
· Statistics: Uses thread-safe counters to update and display metrics every 0.5 seconds.

Disclaimer

This tool is intended solely for:

· Testing your own network infrastructure.
· Educational purposes to understand network protocols and security.

The authors are not responsible for any misuse or damage caused by this software. Always obtain proper authorization before testing any system.

License

This project is licensed under the MIT License – see the LICENSE file for details.

Credits

· Developed by @rejerks and WLZBI.
· Built with Python and the rich library.

```
