<div align="center">

<img src="images/icon.png" width="96" alt="">

# weterm

**A fast terminal client for people who live in other people's servers.**

SSH, SFTP, remote desktops, tunnels and an encrypted vault, in one window.<br>
For Windows and Linux.

[![Version](https://img.shields.io/github/v/release/weto91/weterm-terminal?label=version&color=2f6690)](https://github.com/weto91/weterm-terminal/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/weto91/weterm-terminal/total?label=downloads&color=2f6690)](https://github.com/weto91/weterm-terminal/releases)

[**Download**](#download) · [What it does](#what-it-does) · [First steps](#first-steps) · [What is new](CHANGELOG.md) · [Español](README.es.md)

<img src="images/window.png" alt="weterm connected to a server: its files on the left, the terminal on the right and the server's resources at the bottom">

</div>

## Download

| System | File |
|---|---|
| **Windows 10 and 11** | [Installer](https://github.com/weto91/weterm-terminal/releases/latest/download/weterm-windows-setup.exe) · [Portable, nothing to install](https://github.com/weto91/weterm-terminal/releases/latest/download/weterm-windows-portable.exe) |
| **Debian 12, Ubuntu 22.04** or later | [.deb package](https://github.com/weto91/weterm-terminal/releases/latest/download/weterm-linux-x86_64.deb) |
| **Any other Linux** | [AppImage](https://github.com/weto91/weterm-terminal/releases/latest/download/weterm-linux-x86_64.AppImage) |

Every version, with its checksums, is in [Releases](https://github.com/weto91/weterm-terminal/releases). weterm tells you when there is a new one.

### The first time you open it

weterm doesn't have a paid signature yet, so there is one extra step:

- **Windows:** "More info" → "Run anyway".
- **Linux (AppImage):** make it executable first.

  ```bash
  chmod +x weterm-linux-x86_64.AppImage
  ```

## What it does

### Every connection in one place

SSH, Telnet, serial port, FTP, VNC, RDP and local consoles, plus [NoMachine](https://www.nomachine.com) through its own program. Keep them in folders with tags and colors, edit many at once, and open a whole folder with one click.

Coming from another program? weterm imports your sessions from **MobaXterm, PuTTY, KiTTY, WinSCP, FileZilla, mRemoteNG, WindTerm, OpenSSH** and `.rdp` files.

### Your files, next to the terminal

When you connect, the server's files show up on their own, over the same connection. Drag them both ways, change permissions and owners, or edit them in the built-in editor, which knows the language, completes code and warns you if somebody else changed the file. The list is a table: sort it, choose its columns and make them as wide as you want.

### Paste your notes, run them one by one

You have ten commands in your notes. Paste them all and the third one swallows the rest. weterm runs them **line by line**: each waits for the previous one to finish, and if one fails, it stops and lets you decide.

<img src="images/line-by-line.png" alt="A list of commands running line by line: three done, one failed and one waiting">

### Passwords you don't have to type

An encrypted vault keeps them, and connecting never asks for anything. It also fills them in when you type `ssh`, `scp` or `ftp` in a local console. Bring them from **Bitwarden** or your own **Vaultwarden**, or take them there. And if you ended up with the same password saved twenty times, merge them into one: your sessions won't notice.

<img src="images/credentials.png" alt="The credentials window, with the repeated ones grouped to merge them">

### Tunnels you can understand

Local, remote and SOCKS, set up on a drawing of where things go. They can start with weterm and come back by themselves when they drop.

<img src="images/tunnels.png" alt="A tunnel shown as a diagram, from this computer to a database behind a server">

### And also

- **The server at a glance:** processor, memory, disk, network and latency at the bottom. Click one for commands to look into it, only the ones that server has.
- **Highlighting** of errors, warnings and addresses in any output, and syntax for 25 languages. It never changes the colors a program chose.
- **Network tools:** find computers, scan ports, capture packets, and start an HTTP, FTP, TFTP, SSH, NFS, VNC, DNS, Syslog, NTP or iperf3 server.
- **Scripts** that ask before running, **macros**, quick commands, split panes, typing in many terminals at once, and a **Git** panel for the project you are in.
- **SSH as it should be:** keys, agent, second factor, jump servers, SOCKS and HTTP proxies, X11 and reconnecting on its own.
- **Tabs in groups,** with a name and a color, that collapse with a click.
- **With WetNotes,** on Windows: your sessions and their files, right inside WetNotes, with weterm connecting behind the scenes. Passwords never leave weterm. Off until you turn it on and accept it.
- **Your way:** nine themes and one with your own colors, an icon bar with what you choose, and every shortcut can be changed. In English and Spanish.
- **Everything explains itself:** hover over anything and it tells you what it is and what it does.

<img src="images/themes.png" alt="The appearance settings, with the themes">

## First steps

1. Press **+** and choose the kind of session. For SSH, the server and the user are enough: you can paste `user@server:port` in one go.
2. Accept the server's fingerprint and type the password. weterm offers to save it.
3. Next time, it is one click in **My sessions**.

Not sure where something is? `Ctrl+Shift+P` finds any function by its name.

## Your data stays yours

- No account and no telemetry. The only thing weterm asks the internet by itself is whether there is a new version, and you can turn it off.
- Passwords are encrypted on your computer (Argon2id and XChaCha20-Poly1305). If you forget the master password, nobody can recover them.
- Passwords are never written in the sessions file, so you can copy it anywhere.

In detail: [privacy policy](PRIVACY.md).

## You may also need

| For | On | What |
|---|---|---|
| Capturing packets | Windows | [Npcap](https://npcap.com): weterm downloads it and opens its installer |
| Seeing a server's graphical programs (X11) | Windows | An X server, such as [VcXsrv](https://github.com/marchaesen/vcxsrv) |
| NoMachine sessions | Any | [NoMachine](https://www.nomachine.com/download) |

## Something wrong, or missing?

[Open an issue](https://github.com/weto91/weterm-terminal/issues/new) in English or Spanish. Say which system you use, your version (*Help › About weterm*) and what you were doing. Please don't include passwords or the names of your servers.

This repository holds the downloads, this documentation and the issues, not the source code.

## License

[MIT with visible attribution](LICENSE): use it, change it and share it for anything, also to sell it. If you put it, or part of it, in another application, that application must show its users my name, **Álvaro Rubio Adán**, and a link to this repository.

## Made with

[Tauri](https://tauri.app) and [Rust](https://www.rust-lang.org), [Solid](https://www.solidjs.com), [alacritty_terminal](https://github.com/alacritty/alacritty), [xterm.js](https://xtermjs.org), [russh](https://github.com/Eugeny/russh), [IronRDP](https://github.com/Devolutions/IronRDP), [noVNC](https://novnc.com), [CodeMirror](https://codemirror.net), [Lucide](https://lucide.dev) icons, and the JetBrains Mono and IBM Plex Sans typefaces. The way of working owes a lot to [WindTerm](https://github.com/kingToolbox/WindTerm) and [MobaXterm](https://mobaxterm.mobatek.net); the code, the icons and the look are its own. Every component keeps its license: [THIRD-PARTY.txt](THIRD-PARTY.txt).
