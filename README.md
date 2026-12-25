# Hopline

Hopline is a desktop SSH client for Linux. Save your servers, click connect, and get a terminal tab.

- Imports your hosts from `~/.ssh/config` on first launch, including `ProxyJump` chains, and finds the ones you add there later with **Find new hosts**.
- Updates itself: when a new version is out, Hopline offers it in a card at the bottom of the sidebar, and **Restart to update** installs it. Every update is signed and checked before it installs.
- Shares hosts with your team as a collection file: **Export collection** saves a host and its jump servers, without passwords, and **Import hosts** adds them on another computer.
- Logs in with an SSH key, a password or ssh-agent. Remembered passwords go to the system keyring, never to a plain file.
- Reaches servers through one or more jump servers, with a host key check and login at every step.
- Opens tunnels to databases and other services that only a server can reach, and reconnects them when the network drops.
- Checks host keys on first connect, and blocks a changed, revoked or other-type key with no way to click past it.
- Keeps each connection in its own terminal tab, with zoom and a full-window view. Opens a shell on your own computer too, and lets each terminal have its own colour theme.
- Copies files to and from your servers without scp: beside the terminal, between any two servers on the Files page, or to several servers at once. Deletes files and folders too, always after asking.
- Streams a server's log file to this computer as the server writes it, one file per day, and deletes the days you no longer need.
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

### Updates

From 0.5.0 on, you install Hopline once. When a new version is out, Hopline shows a card with **Hopline <version>** at the bottom of the sidebar. Click **What's new** to read the changes and **Restart to update** to install it; the download shows inside the card. **Later** shrinks the card to a small version tag beside the Hopline version until the next launch: click the tag to bring it back. (0.5.0 and 0.5.1 show a bar at the top of the window instead, with **Update and restart**.) Hopline also looks once a day while it stays open. To look right away, open **Help** at the bottom of the sidebar and click **Check for updates**.

Every update is signed. Hopline checks the signature before installing and refuses a file that does not match. The .deb and .rpm updates ask for your password, as any system package install does. The AppImage replaces itself and asks nothing. Your hosts, tunnels, streams and saved passwords stay.

Versions before 0.5.0 cannot update themselves: install 0.5.0 by hand once, the same way as above.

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

A terminal tab opens on the **Terminals** page. Drag a tab along the bar to reorder it. End the session with **Disconnect** in the host's menu, or by typing `exit` in the terminal. **Disconnect** ends everything on that host at once: its terminals, its connection on the Files page, and the streams and tunnels that read through it.

If Hopline later shows a red "host key changed" card, stop and check with whoever runs the server. A changed key can mean the server was rebuilt, or that someone is intercepting the connection. Only choose **Forget saved key** once you know the server was rebuilt.

### Hosts you added to ~/.ssh/config later

Hopline reads `~/.ssh/config` on first launch. To pick up hosts you added there since, click **Find new hosts** on the **Hosts** page. Hopline reads the file again and lists only the hosts it does not have yet: a host already saved under the same name, or at the same address and port, is left out. Tick the ones you want and click **Add**. Nothing is added until you do, and your file is never changed. Afterwards the button shows how many new hosts are still left to add.

### Share hosts with your team

To give a teammate a host, open its **⋯** menu on the **Hosts** page and click **Export collection**. Hopline saves a `.hopline` file in your Downloads folder with the host and every jump server its route goes through. The file never holds a password or a private key. For a key login it holds only the key's path, such as `~/.ssh/id_ed25519`. An export never overwrites an earlier file; the next one is named `-2`, `-3` and so on.

To import one, click **Add host**, then **Import hosts…**. Drop the file on the box or click **Choose file…**. Hopline imports only collections made by Hopline. Before anything is saved it shows what happens to each host:

- **New**: saved under its own name.
- **Already saved**: a saved host has the same address, port and user. It is skipped, and the imported hosts go through the saved one.
- **Name taken**: another server already uses the name, so the host is saved as `name-2`.

A host whose key file is not on your computer still imports, with a warning. After the import, Hopline asks for the password of each new password host and keeps it in the system keyring. Click **Skip, ask when I connect** to type it later instead.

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
- **To several servers at once:** on the **Files** page, click **Send to several servers…**, then pick the servers and the files. Each server gets the same files in the same folder, two at a time, with its own progress bar and **Retry** if it fails.
- **Delete:** right-click a file or folder and choose **Delete…**, or tick rows and press the **Delete** key. Right-clicking a ticked row deletes every ticked row; right-clicking any other row deletes just that one. Hopline lists what will go and where, and deletes nothing until you click **Delete**. A folder goes with everything in it. Deleting a link removes only the link. While a delete runs you can click **Hide**; it carries on.

To find a file in a long folder, type part of its name in **Find in this folder** under the path; Escape shows every file again. Click a folder path to see the folders you recently copied files from or to, on your computer and on that server. Only finished copies add to that list, so browsing doesn't fill it.

When a file is already there, Hopline asks whether to replace it or skip it. A copy keeps its temporary name until it is complete, so an interrupted copy never leaves half a file in place of a good one. Copies keep going when you switch pages, and stop when you close Hopline.

### Follow a server's log on this computer

A stream copies each new line of a log file on a server, such as an application's log on a UAT server, into a file on your computer.

1. On the **Streams** page, click **Add stream**.
2. Pick the server and give the log file's path, such as `/var/log/myapp/app.log`, or click **Browse…**. Only text log files can be streamed.
3. The copy goes to `~/hopline-logs/<server>/` with the log's own name, unless you choose another folder or name.
4. Choose how long to keep the logs: 3 days unless you change it, a number of days, **Forever** to never delete them, or until a date. Click **Start streaming**.

With many streams, type in the search bar on the **Streams** page to find one by its name, server or log file.

Click a stream to open its lines in a window over the page, where they arrive as the server writes them, with each level coloured. Search them as you would in Grafana: type words or a regular expression, pick the levels to show (Error, Warn, Info, Debug), and choose today's copy or every day the stream keeps. Press **Enter** to leave a gap after the last line, as you would in `tail -f`, so the lines that arrive next stand apart. **Refresh** reads the copy again. **Maximize** gives the lines the whole window, and **Theme** gives each stream its own colours. **Follow in a terminal** opens a terminal on this computer, named after the stream, that shows the copy as it grows (`tail -F`). Press Ctrl+C to stop following and keep the terminal as a shell in the copy's folder, to run `grep` or any other command on it. Its **Back to the lines** button takes you back to the window. **Open file** opens the copy in your usual app.

Today's lines go to the file you named. When a day is over, its file takes the date in its name, such as `app.2026-12-23.log`, and the days past keeping are deleted, unless the stream keeps them forever. A stream copies while Hopline is open. When Hopline opens again, or the network comes back, it copies what the server wrote meanwhile. When the server rotates the log, the stream follows the new file. The copies are readable only by you, and nothing is installed or changed on the server.

### Terminal zoom and full-window view

| Action | Keys |
| --- | --- |
| Copy the selection | Ctrl+Shift+C |
| Paste | Ctrl+Shift+V |
| Zoom in | Ctrl+= |
| Zoom out | Ctrl+- |
| Reset zoom | Ctrl+0 |
| Full-window terminal, on and off | F11, or the **Maximize** button |
| New host | Ctrl+Shift+T |
| Close the current tab | Ctrl+Shift+W |

Copy and paste take Shift, so plain Ctrl+C still interrupts the running program. Hopline remembers your zoom level. Escape always goes to the terminal, so programs like vim keep working in the full-window view.

### A terminal on your own computer

Pick **This computer** in the **New terminal** menu, or click **Open on this computer** when no terminal is open. Hopline starts your usual shell (`$SHELL`) in your home folder, in a tab like any other: zoom, copy and paste and the shortcuts all work the same. There is no host to save and nothing to log in to. When the shell exits, **Start again** opens a fresh one in the same tab.

### Terminal theme

Every terminal opens in Hopline's own colours, the ones it has always had. To give one terminal a different look, click **Theme** above it and pick from the list, or search it. Only that terminal changes, so a production server can look different from your laptop. A theme lasts as long as its tab; a new terminal opens in Hopline's colours again.

In the theme search, type part of a name or its short name: `tn` finds Tokyo Night. There are 23 themes:

| Theme | Short name | Background |
| --- | --- | --- |
| Hopline (default) | `HL` | Dark |
| Hopline Dusk | `HLD` | Dark |
| Ayu Mirage | `AM` | Dark |
| Catppuccin Mocha | `CM` | Dark |
| Dracula | `DR` | Dark |
| Everforest Dark | `EF` | Dark |
| GitHub Dark | `GHD` | Dark |
| Gruvbox Dark | `GBD` | Dark |
| Kanagawa Wave | `KW` | Dark |
| Monokai Pro | `MP` | Dark |
| Night Owl | `NO` | Dark |
| Nord | `ND` | Dark |
| One Half Dark | `OHD` | Dark |
| Rose Pine | `RP` | Dark |
| Solarized Dark | `SD` | Dark |
| Tokyo Night | `TN` | Dark |
| Tomorrow Night | `TMN` | Dark |
| Catppuccin Latte | `CL` | Light |
| GitHub Light | `GHL` | Light |
| Gruvbox Light | `GBL` | Light |
| One Half Light | `OHL` | Light |
| Rose Pine Dawn | `RPD` | Light |
| Solarized Light | `SL` | Light |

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

The .deb and .rpm add these commands. With the AppImage, put the command after the file name, such as `./Hopline_<version>_amd64.AppImage host connect server1`. `hopline help` lists every command.

## Where Hopline keeps its files

| Path | Holds |
| --- | --- |
| `~/.config/hopline/hosts.toml` | Saved hosts |
| `~/.config/hopline/tunnels.toml` | Saved tunnels |
| `~/.config/hopline/streams.toml` | Saved log streams |
| `~/.config/hopline/known_hosts` | Host keys you trusted in Hopline |
| `~/.config/hopline/state.toml` | Whether the welcome screen was done |
| `~/.local/state/hopline/hopline.log` | The app log, with no secrets or terminal output |
| `~/.local/state/hopline/recent-folders.toml` | The folders you recently copied files from or to |
| `~/.local/state/hopline/streams/` | How far each stream has read the server's log |
| `~/hopline-logs/` | The copied logs, unless a stream names another folder |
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
| 0.4.1 | A terminal on your own computer, terminal themes, delete files from the Files views, **Find new hosts** for hosts added to `~/.ssh/config` later, log streams that copy a server's log to this computer, and servers imported without a key file ask for the password when ssh-agent cannot log in |
| 0.4.2 | Host collections: export a host and its jump servers without passwords, and import them with checks for saved servers and taken names. Search on the Streams page and in the Files views, keep logs forever, a gap on Enter and a Refresh button in the log window, terminal tabs that stay on one line, theme short names, and no browser menu on right-click |
| 0.5.0 | Updates inside the app, signed and checked before they install, and Hopline no longer crashes when it quits |
| 0.5.1 | **Check for updates** in Help, to look for a new version right away |
| 0.5.2 | The update offer is a card at the bottom of the sidebar, with the notes as a list and the download inside it |
| 0.5.3 | Safer downloads, fixes for copying files and for dialogs, and lower memory use over long sessions |
| Next | Remote and SOCKS tunnels, and a tray icon that keeps tunnels running with the window closed |
| Later | Host groups |

## Report a problem

Open an issue on the [Issues page](https://github.com/abhinandstack/hopline-releases/issues). Say which file you installed, your Linux version and desktop, and what happened. The log at `~/.local/state/hopline/hopline.log` helps, and it holds no passwords or terminal output.
