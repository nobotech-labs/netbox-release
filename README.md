# Netbox IDE

**Netbox IDE** is a lightweight C# & .NET IDE: a native desktop code studio for ASP.NET Core, .NET and EF Core projects.

**[Official website: nobotech.org/netbox](https://nobotech.org/netbox)** • **[Latest release](https://github.com/nobotech-labs/netbox-release/releases/latest)** • **[Nobotech](https://nobotech.org)**

This repository hosts the official binary releases and installers for Netbox IDE.

## Download

Get the latest version from the [Releases](https://github.com/nobotech-labs/netbox-release/releases/latest) page:

| Platform | File |
|---|---|
| Windows (x64) | `Netbox_<version>_x64-setup.exe` |
| Linux (Debian / Ubuntu, x64) | `netbox_<version>_amd64.deb` |

## Requirements

- Windows 10 / 11 (x64), or a Debian-based Linux (x64)
- .NET SDK (8.0, 9.0 or later) for building and running .NET projects

## For the app

`endpoints.json` in this repository is read by Netbox at startup to find its service endpoints. It is produced and signed by the release tooling; do not edit it by hand.

---

© Nobotech Labs
