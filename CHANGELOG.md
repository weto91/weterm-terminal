# Changelog

All notable changes to weterm. Leer en [español](CHANGELOG.es.md).

## 1.2.0

### With WetNotes, on Windows

- Your sessions, with their folders and colors, show up in WetNotes, and from there you can browse and edit the files on their servers. weterm connects behind the scenes, without opening tabs.
- Passwords never leave weterm. If something has to be asked, weterm asks it and says what it is for.
- It is off by default: turn it on in Settings, under Connections. The first time, you have to accept it and compare a code. There you can see what it is connected to, and take the permission back at once.

### Files on the servers

- When a file is replaced over FTP, the old one is not deleted until the new one is in place.
- Replaced files also keep their owner, if the server allows it, and while they are being copied nobody can read them who couldn't read the old one.
- On some FTP servers, links didn't show up, nor did files starting with a dot even when asked for. Now they do.

### Clearer

- weterm only opens once: if it was already open, opening it again brings it to the front.

## 1.0.3

### Clearer

- New icon: the paper W from WetNotes, with the console's cursor next to it.

## 1.0.2

### Clearer

- Buttons change color right away when you move the mouse over them. The fade is only for what opens: windows, menus and notices.
- Themes, drop-down lists, switches and colors also light up under the mouse.

## 1.0.1

### Tabs

- Tabs go in groups with a name and a color, which collapse with a click and move as one. Pick several with Ctrl, or drag them to the group.
- Each tab outside a group can have its own color. With “Restore tabs on open”, in Settings, groups and colors come back with them.

### Colors and icons

- Scripts, macros and quick commands can have a color. And it can be any color, in sessions and tunnels too.
- The commands for processor, memory, disk and network have an icon that tells what each one does.

### Files

- File lists are now a table: with the permissions as in ls -l, and the user and the group. You can also see when each one changed.
- Sort by any column, and right-click to choose which ones to see. Each one is as wide as you want, the name too: if they don't all fit, there is a scroll bar below.

### Safer to change or delete

- When you rename a session, the ones that go through it still connect.
- Before deleting a session, a script or a macro used elsewhere, weterm tells you where. Whatever went through that session keeps its address.
- Security: a session file made with bad intent could run a command on your computer. Now whatever you import always arrives without those commands and with its tunnels turned off.
- What you change in a session shows in its tabs, in other windows too. A new address or password is used when reconnecting and when tabs are restored.

### Clearer

- The server's files and this computer's are on the terminal's background, so they no longer blend in with the menus.
- Windows, menus and notices appear with a very short fade. With the keyboard, right away.
- weterm opens the way you left it: the window in its place and with its size, and the left panel as it was, closed too. Session and editor windows remember their size.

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
