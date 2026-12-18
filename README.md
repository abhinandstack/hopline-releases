# Hopline

Hopline is a desktop SSH client for Linux. Save your servers, click connect, and get a terminal tab.

- Imports your hosts from `~/.ssh/config` on first launch, including `ProxyJump` chains.
- Logs in with an SSH key, a password or ssh-agent. Remembered passwords go to the system keyring, never to a plain file.
- Reaches servers through one or more jump servers, with a host key check and login at every step.
- Opens tunnels to databases and other services that only a server can reach, and reconnects them when the network drops.
- Checks host keys on first connect, and blocks a changed, revoked or other-type key with no way to click past it.
- Keeps each connection in its own terminal tab, with zoom and a full-window view.
- Copies files to and from your servers without scp: beside the terminal, between any two servers, or to several servers at once.
- Logs in to a saved host, or starts a saved tunnel, from any terminal: `hopline.connect server1`, `hopline.tunnel start oracle-db`.
- Sends no telemetry. Hopline opens only the SSH connections you ask for.

This repository holds Hopline's releases. Download the latest version from the [Releases page](https://github.com/abhinandstack/hopline-releases/releases/latest).

## Install

Hopline needs a 64-bit Intel or AMD (x86_64) machine. Download the file for your system from the latest release.

| System | File | Install |
| --- | --- | --- |
| Ubuntu 22.04 or newer, Debian 12 or newer | `Hopline_<version>_amd64.deb` | `sudo apt install ./Hopline_<version>_amd64.deb` |
| Fedora and other RPM systems | `Hopline-<version>-1.x86_64.rpm` | `sudo dnf install ./Hopline-<version>-1.x86_64.rpm` |
| Any other Linux | `Hopline_<version>_amd64.AppImage` | `chmod +x Hopline_<version>_amd64.AppImage`, then run it |

After installing the .deb or .rpm, open Hopline from your app menu, or run `hopline` in a terminal.

### Check your download

Each release has a `SHA256SUMS` file. Download it into the same folder as the package, then run:

```bash
sha256sum --ignore-missing -c SHA256SUMS
```

The line for your file must end in `OK`. If it doesn't, delete the file and download it again.

## Connect to a server

New to Hopline? Open **Guide** at the bottom of the sidebar. It walks you from your first server to a database on your laptop, step by step, and covers what to do when something goes wrong.

1. On the **Hosts** page, click **Add host**.
2. Enter the hostname or IP address, the port, and your username. Choose how to log in: SSH key, password or SSH agent.
3. Click **Save & connect**.
4. The first time you connect to a server, Hopline shows its host key fingerprint. Compare it with the one your server admin gave you, then click **Trust & connect**.

A terminal tab opens on the **Terminals** page. End the session with **Disconnect** in the host's menu, or by typing `exit` in the terminal.

If Hopline later shows a red "host key changed" card, stop and check with whoever runs the server. A changed key can mean the server was rebuilt, or that someone is intercepting the connection. Only choose **Forget saved key** once you know the server was rebuilt.

### Go through jump servers

Some servers can only be reached from another server, often called a bastion. Add the bastion as a host first. Then, in the other host's form, add it under **Jump hosts**. Add more than one to go through several servers in order. The form shows the whole route, such as `you → bastion → app-1 → db-server`, and the matching `ssh -J` command.

Hopline checks the host key and logs in at every server on the route. A trust card or password prompt names the server it is about.

### Reach a database through a server

When a database only accepts connections from a server, a tunnel carries your database client's connection through that server.

1. Add the server as a host, with its jump hosts if it needs them.
2. On the **Tunnels** page, click **Add tunnel**.
3. Choose the server under **Through server**. Enter the database address as that server sees it, such as `10.0.3.7` and port `5432`, under **Destination host** and **Destination port**.
4. Keep the suggested **Local port**, such as `15432`, or pick your own. Click **Save & start**.
5. Point your database client at `127.0.0.1` and the local port, for example `psql -h 127.0.0.1 -p 15432`.

A tunnel listens on your own computer only, so nobody else on your network can use it. If the connection drops, the tunnel reconnects by itself. Tick **Start automatically when Hopline opens** for tunnels you use every day.

### Copy files without scp

Hopline copies files over the same connection a terminal uses, through the same jump servers and host key checks. A missing folder is made on the way.

- **Beside a terminal:** click **Files** above the terminal to see that host's files. Pick files and click **Download**, click **Upload**, or drop files from your desktop onto the list.
- **On the Files page:** each side shows this computer or any saved host. Pick files on one side and click **Copy** toward the other. Between two servers, the files pass through Hopline on your computer, so the servers never need to reach each other.
- **To several servers at once:** on the **Hosts** page, tick the hosts and click **Send files…**. Each server gets the same files in the same folder, two at a time, with its own progress bar and **Retry** if it fails.

Click a folder path to see the folders you recently copied files from or to, on your computer and on that server. Only finished copies add to that list, so browsing doesn't fill it.

When a file is already there, Hopline asks whether to replace it or skip it. A copy keeps its temporary name until it is complete, so an interrupted copy never leaves half a file in place of a good one. Copies keep going when you switch pages, and stop when you close Hopline.

### Watch logs across servers

When several terminals are open, click **Log mode** in the terminal bar to tile them all at once, one pane per server, for watching logs from different servers side by side. Click a pane to type in it, or its **Open full** button to go back to a single terminal.

Press **Ctrl+Shift+F** in any terminal to search its whole scrollback. Step through matches with the arrows or Enter, and match case or read the search as a regular expression.

### Terminal zoom and full-window view

| Action | Keys |
| --- | --- |
| Copy the selection | Ctrl+Shift+C |
| Paste | Ctrl+Shift+V |
| Find in the scrollback | Ctrl+Shift+F |
| Zoom in | Ctrl+= |
| Zoom out | Ctrl+- |
| Reset zoom | Ctrl+0 |
| Full-window terminal, on and off | F11, or the **Maximize** button |
| New host | Ctrl+Shift+T |
| Close the current tab | Ctrl+Shift+W |

Copy and paste take Shift, so plain Ctrl+C still interrupts the running program. Hopline remembers your zoom level. Escape always goes to the terminal, so programs like vim keep working in the full-window view.

## From any terminal

You can use the hosts and tunnels you saved in Hopline from any terminal, without opening the app. Add the host or tunnel in Hopline first. The commands only know what Hopline has saved.

| Command | Does |
| --- | --- |
| `hopline.host connect server1` | Logs in to `server1` in this terminal |
| `hopline.connect server1` | The same, shorter |
| `hopline.host disconnect server1` | Ends `server1`'s sessions in other terminals |
| `hopline.tunnel start oracle-db` | Starts the `oracle-db` tunnel in the background |
| `hopline.tunnel stop oracle-db` | Stops it |
| `hopline.host list`, `hopline.tunnel list` | Shows what is saved, and what runs from a terminal |

Use the names you gave in Hopline. Case does not matter, and `oracle db` finds `oracle-db`, with or without quotes. A connection goes through the same jump servers and checks the same host keys as the app. The first time, the terminal asks you to trust each server's key and for any password, and can save the password in your keyring. End a terminal session with `exit` or `hopline.host disconnect`.

A tunnel started from a terminal keeps running after you close the terminal, until `hopline.tunnel stop` or a restart. A tunnel runs in one place at a time: stop it in the app before you start it from a terminal, and the other way round.

The .deb and .rpm add these commands. With the AppImage, put the command after the file name, such as `./Hopline_0.4.0_amd64.AppImage host connect server1`. `hopline help` lists every command.

## Where Hopline keeps its files

| Path | Holds |
| --- | --- |
| `~/.config/hopline/hosts.toml` | Saved hosts |
| `~/.config/hopline/tunnels.toml` | Saved tunnels |
| `~/.config/hopline/known_hosts` | Host keys you trusted in Hopline |
| `~/.config/hopline/state.toml` | Whether the welcome screen was done |
| `~/.local/state/hopline/hopline.log` | The app log, with no secrets or terminal output |
| `~/.local/state/hopline/recent-folders.toml` | The folders you recently copied files from or to |
| `~/.local/state/hopline/run/` | Which sessions and tunnels run from a terminal, and each tunnel's log |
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
| 0.2 | Jump hosts, tunnels to databases and other services, terminal zoom and full-window view, a new look |
| 0.2.1 | Several terminals on one host, an in-app guide, an animated "reach your first database" checklist, a launch screen, and a new app icon |
| 0.3.0 | `hopline.host connect`, `hopline.tunnel start` and the other terminal commands, and an icon on every host and tunnel |
| 0.4.0 | Copy files without scp: a Files panel beside the terminal, a two-sided Files page with server-to-server copies, sending to several servers at once, and recent folders |
| Next | Remote and SOCKS tunnels, and a tray icon that keeps tunnels running with the window closed |
| Later | Automatic updates, signed packages and host groups |

## Report a problem

Open an issue on the [Issues page](https://github.com/abhinandstack/hopline-releases/issues). Say which file you installed, your Linux version and desktop, and what happened. The log at `~/.local/state/hopline/hopline.log` helps, and it holds no passwords or terminal output.
