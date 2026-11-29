# qstate

`qstate` (Quantum State) is a terminal dashboard that shows what is installed and running on a Linux server. It lists the packages with their dependencies, the systemd services and timers, the Docker containers, the websites nginx serves (with TLS expiry), and the open ports. An overview tab shows the OS, kernel, uptime, hardware and disk usage per mount, a snapshot of CPU, memory, network and the busiest processes, and warns about expiring certificates, failed services, full disks and pending apt updates.

It is meant for the moment you SSH into a server you haven't touched in months and need to know what's on it. It changes nothing on the server unless you press `c` to start, stop or restart a service or container. The resources snapshot is taken when you open the overview, so for live CPU or memory graphs use btop.

This repository holds the release binaries only. The source code is private.

## Requirements

Ubuntu 20.04 or newer on x64. `qstate` is a single binary and needs nothing else installed.

## Install

```
curl -fL -o /tmp/qstate https://github.com/luto2/quantum-state-releases/releases/latest/download/qstate-linux-x64
sudo install -m 755 /tmp/qstate /usr/local/bin/qstate && rm /tmp/qstate
qstate
```

To install a specific version, replace `latest/download` with `download/v2.0.0` (or another tag from the [releases page](https://github.com/luto2/quantum-state-releases/releases)).

`qstate` runs without root and shows what a normal user can read; each tab says what needs root. Run `sudo qstate` to see everything and to use `c`.

## Update and remove

To update, run the first two install lines again. To remove it, delete `/usr/local/bin/qstate`.

## Keys

| Key | Does |
|---|---|
| `f` | filter the current list |
| `r` | reload |
| `h`, `F1` | help, with every key for the current tab |
| `l` | logs for the selected service or container |
| `c` | start, stop or restart the selected service or container (needs root) |
| `Enter` | jump to the related item (a service's package, a warning's cert or unit) |

## Changes

Each release lists its changes on the [releases page](https://github.com/luto2/quantum-state-releases/releases).
