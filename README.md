# qstate

`qstate` (Quantum State) is a terminal dashboard that shows what is installed and running on a Linux server. It lists the packages with their dependencies, the systemd services and timers, the Docker containers, the websites nginx serves (with TLS expiry), and the open ports. An overview tab shows the OS, kernel, uptime, hardware and disk usage per mount, and warns about expiring certificates, failed services and full disks.

It is meant for the moment you SSH into a server you haven't touched in months and need to know what's on it. It only reads, never changes anything. It doesn't draw live CPU or memory graphs; btop does that.

This repository holds the release binaries only. The source code is private.

## Requirements

Ubuntu 20.04 or newer on x64. `qstate` is a single binary and needs nothing else installed.

## Install

```
curl -fL -o /tmp/qstate https://github.com/luto2/quantum-state-releases/releases/latest/download/qstate-linux-x64
sudo install -m 755 /tmp/qstate /usr/local/bin/qstate && rm /tmp/qstate
sudo qstate
```

To install a specific version, replace `latest/download` with `download/v1.0.0` (or another tag from the [releases page](https://github.com/luto2/quantum-state-releases/releases)).

`qstate` needs root to read every service, socket and container. Without it, it exits with `qstate needs root. Run it with: sudo qstate`.

## Update and remove

To update, run the first two install lines again. To remove it, delete `/usr/local/bin/qstate`.

## Keys

| Key | Does |
|---|---|
| `f` | filter the current list |
| `r` | reload |
| `h`, `F1` | help, with every key for the current tab |
| `l` | logs for the selected service or container |
| `Enter` | jump to the related item (a service's package, a warning's cert or unit) |

## Changes

Each release lists its changes on the [releases page](https://github.com/luto2/quantum-state-releases/releases).
