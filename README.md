# 🛠️ Kali Linux Utility Scripts

A collection of Bash scripts for hardware and network recovery on Kali Linux.

## Scripts Included:
* [cite_start]**wifi-reset**: Detects all wireless interfaces, resets them to managed mode, and restarts NetworkManager. [cite: 4, 5, 6]
* [cite_start]**usb-reload**: Software-level reload for specific USB HID devices (1-9:1.0, 1-9:1.1). [cite: 1, 2, 3]

## Usage:
1. `chmod +x wifi-reset usb-reload`
2. `sudo ./wifi-reset` or `sudo ./usb-reload`
