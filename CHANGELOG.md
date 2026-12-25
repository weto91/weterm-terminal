# Changelog

All notable changes to weterm. Leer en [español](CHANGELOG.es.md).

## 1.0.0 · The first one for everybody

### New

- For Windows and Linux, and from now on in a public repository.
- A list of commands runs line by line: each waits for the previous one to finish, stops if one fails and never swallows the answers. Pause it, repeat a line or go one at a time, in one or several terminals.
- Scripts, macros and quick commands go in folders, by dragging them or from their menu.
- Git follows the console: its panel shows up when you enter a project's folder.

### Clearer

- What can't be used in a menu is grayed out, and says what it needs.
- The explorer only shows with a server in front, with the transfers among its icons. The side bar keeps what you use with the terminal.
- Themes have one-word names: Classic, Snow, Mist, Neon, Lavender, Dusk, Earth, Ocean and Forest. Dusk no longer has blue windows.

### Fixed

- The notice about new versions works: it used to look in a private repository.

## 0.x · Alpha

### Sessions

- Local terminal, SSH, Telnet, serial port, FTP, VNC, RDP and NoMachine, in folders, with tags and colors.
- Each session has its own tabs: basic, advanced, terminal, network and bookmark.
- Connect through a SOCKS, HTTP or Telnet proxy, a command, or another SSH server.
- Graphical programs from the server (X11), and commands, scripts or macros on connect.
- Run every session in a folder; import and export, also from MobaXterm, PuTTY and others.
- Pick several with Ctrl or Shift and edit them at once: only what you touch changes.
- Open sessions stand out in the list, and folders can have any color.
- Each one in a tab or in its own window.
- Reconnects on its own when the link drops.
- What you save when connecting always comes back: also the password of the proxy, of a key and of the jump server.

### Terminal

- Tabs, split panes and typing in several at once.
- MobaXterm's colors, and highlighting of errors, warnings and addresses, also in vim.
- Search, links, history suggestions and typo correction.
- Record to a file only what stays on screen, save the output so far, and take pictures.
- Automatic syntax from what is on screen, or pick one of 25: shell, Cisco, Perl, SQL, Python, Go, Rust, PHP…
- ZMODEM transfers.

### Files

- SFTP and FTP browser that opens on connect, with a transfer queue. Creates files and folders on both sides.
- Permissions for everything inside too, owner and group, and symbolic links.
- Drag both ways, also to Windows Explorer.
- Built-in editor in its own window: detects the language, colors it, completes code and marks errors.

### Security

- Passwords in an encrypted vault that tells where each one is used. The master password is only needed to see or change them.
- When you type ssh, scp, sftp, ftp or telnet in a local console, the saved password is filled in.
- SSH keys: create them, sort them, and let weterm pick the one that works.
- Bring credentials from Bitwarden or your own Vaultwarden, and take them there.
- Merge the repeated ones without any session noticing, change several at once and group them.
- Import and export passwords, also in MobaXterm's format.
- Screen lock and server fingerprint checks.

### Network

- Local, remote and SOCKS tunnels drawn as a diagram, saved and self-healing.
- Tunnels through a session that is already open.
- HTTP, FTP, TFTP, SSH, Telnet, NFS, VNC, iperf3, Syslog, DNS and NTP servers.
- Find computers, scan ports and capture packets.
- Server resources in the status bar. Click them for commands to look into them, only the ones that server has.

### Made to fit

- Icon bar and keyboard shortcuts you can change, with any icon in the color you like.
- Nine themes, and another with the five colors you choose. In Spanish and English.
- Everything explains what it is and what it does when you hover it.
- The whole window can be made bigger or smaller.
- Scripts with a form, macros, quick commands and a Git panel.
- Focus mode and full screen.
