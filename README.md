# Hopline

Hopline is a desktop SSH client for Linux. Save your servers, click connect, and get a terminal tab.

- Imports your hosts from `~/.ssh/config` on first launch.
- Logs in with an SSH key, a password or ssh-agent. Remembered passwords go to the system keyring, never to a plain file.
- Checks host keys on first connect, and blocks a changed, revoked or other-type key with no way to click past it.
- Keeps each connection in its own terminal tab.
- Sends no telemetry. Hopline opens only the SSH connections you ask for.

This repository holds Hopline's releases. Download the latest version from the [Releases page](https://github.com/abhinandstack/hopline-releases/releases/latest).

## Install

Hopline needs a 64-bit Intel or AMD (x86_64) machine. Download the file for your system from the latest release.

| System | File | Install |
| --- | --- | --- |
| Ubuntu 22.04 or newer, Debian 12 or newer | `Hopline_<version>_amd64.deb` | `sudo apt install ./Hopline_<version>_amd64.deb` |
| Fedora and other RPM systems | `Hopline-<version>-1.x86_64.rpm` | `sudo dnf install ./Hopline-<version>-1.x86_64.rpm` |
| Any other Linux | `Hopline_<version>_amd64.AppImage` | `chmod +x Hopline_<version>_amd64.AppImage`, then run it |

After installing the .deb or .rpm, open Hopline from your app menu, or run `hopline-app` in a terminal.

### Check your download

Each release has a `SHA256SUMS` file. Download it into the same folder as the package, then run:

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

The line for your file must end in `OK`. If it doesn't, delete the file and download it again.

## Connect to a server

1. Click **add host**.
2. Enter the hostname or IP address, the port, and your username. Choose how to log in: ssh key, password or ssh-agent.
3. Click **save & connect**.
4. The first time you connect to a server, Hopline shows its host key fingerprint. Compare it with the one your server admin gave you, then click **trust & connect**.

A terminal tab opens. End the session with **disconnect** in the host list, or by typing `exit` in the terminal.

If Hopline later shows a red "host key changed" card, stop and check with whoever runs the server. A changed key can mean the server was rebuilt, or that someone is intercepting the connection. Only choose **forget saved key** once you know the server was rebuilt.

## Where Hopline keeps its files

| Path | Holds |
| --- | --- |
| `~/.config/hopline/hosts.toml` | Saved hosts |
| `~/.config/hopline/known_hosts` | Host keys you trusted in Hopline |
| `~/.config/hopline/state.toml` | Whether the welcome screen was done |
| `~/.local/state/hopline/hopline.log` | The app log, with no secrets or terminal output |
| System keyring, entries named `hopline` | Remembered passwords and key passphrases |

Hopline reads `~/.ssh/config` and `~/.ssh/known_hosts` but never writes to them.

To start over as a first-time user, close Hopline and delete `~/.config/hopline`. This deletes your saved hosts and trusted keys.

## Uninstall

| Installed with | Remove with |
| --- | --- |
| .deb | `sudo apt remove hopline` |
| .rpm | `sudo dnf remove hopline` |
| AppImage | Delete the file |

Your settings in `~/.config/hopline` stay until you delete them.

## Coming next

| Release | Adds |
| --- | --- |
| 0.1 | SSH hosts, connect, host key checks and terminal tabs |
| Next | Jump hosts: reach a server through one or more other servers |
| After that | Port forwarding: local, remote and SOCKS tunnels that reconnect on their own |
| Later | Automatic updates, signed packages and host groups |

## Report a problem

Open an issue on the [Issues page](https://github.com/abhinandstack/hopline-releases/issues). Say which file you installed, your Linux version and desktop, and what happened. The log at `~/.local/state/hopline/hopline.log` helps, and it holds no passwords or terminal output.
