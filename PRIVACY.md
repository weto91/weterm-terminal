# weterm privacy policy

Last updated: January 1, 2027. Leer en [español](PRIVACY.es.md).

**In short:** weterm doesn't collect anything about you. There is no account, no telemetry and no ads, and its author receives no data from you.

## What it keeps, and where

Everything stays on your computer:

- Your sessions, settings, scripts, macros and command history.
- Your passwords, only if you save them, in an encrypted vault (Argon2id and XChaCha20-Poly1305).
- The fingerprints of the servers you have trusted.
- Recordings, captures and screenshots, only when you ask for them and where you choose.

You can delete any of it in weterm. If you got it from the Microsoft Store, uninstalling it removes its data too. Otherwise, delete the `io.github.weto91.weterm` folder from your user's settings folder.

## Who it connects to

- **Your servers:** the ones you tell it to, with the user and password you give it for each one.
- **GitHub,** when it opens, to see whether there is a new version. It sends nothing about you, although GitHub sees your IP address, as with any visit. You can turn it off in *Settings › Features*. The Microsoft Store version doesn't do this: the Store updates it.
- **Bitwarden or your own Vaultwarden,** only if you connect it, to bring or take credentials.
- **npcap.com,** only if you ask it to install Npcap to capture packets.

Also, on Windows, **WetNotes** (by the same author) can see your sessions (name, folder, color, address, port and user) and read, change and delete the files on those servers, with weterm connecting for it. Only if you turn that connection on in Settings and accept it. Everything between the two programs stays on your computer, WetNotes gets no passwords or keys, and you can take the permission back whenever you want.

weterm draws its window with Microsoft Edge WebView2, a Windows component covered by [Microsoft's privacy statement](https://privacy.microsoft.com/privacystatement). If you download weterm from the Microsoft Store, Microsoft handles that download under the same statement.

## Changes and questions

If this policy changes, the new one will be published here with its date. For any question, [open an issue](https://github.com/weto91/weterm-terminal/issues/new); please don't include personal data, because issues are public.
