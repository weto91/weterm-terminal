<div align="center">

<img src="images/icon.png" width="96" alt="">

# weterm

**Un cliente de terminal rápido, para quien vive en servidores ajenos.**

SSH, SFTP, escritorios remotos, túneles y un almacén cifrado, en una sola ventana.<br>
Para Windows y Linux.

[![Versión](https://img.shields.io/github/v/release/weto91/weterm-terminal?label=versi%C3%B3n&color=2f6690)](https://github.com/weto91/weterm-terminal/releases/latest)
[![Descargas](https://img.shields.io/github/downloads/weto91/weterm-terminal/total?label=descargas&color=2f6690)](https://github.com/weto91/weterm-terminal/releases)

[**Descargar**](#descargar) · [Qué hace](#qué-hace) · [Primeros pasos](#primeros-pasos) · [Qué hay de nuevo](CHANGELOG.es.md) · [English](README.md)

<img src="images/window.png" alt="weterm conectado a un servidor: sus archivos a la izquierda, el terminal a la derecha y los recursos del servidor abajo">

</div>

## Descargar

| Sistema | Archivo |
|---|---|
| **Windows 10 y 11** | [Instalador](https://github.com/weto91/weterm-terminal/releases/latest/download/weterm-windows-setup.exe) · [Portable, sin instalar nada](https://github.com/weto91/weterm-terminal/releases/latest/download/weterm-windows-portable.exe) |
| **Debian 12, Ubuntu 22.04** o posteriores | [Paquete .deb](https://github.com/weto91/weterm-terminal/releases/latest/download/weterm-linux-x86_64.deb) |
| **Cualquier otro Linux** | [AppImage](https://github.com/weto91/weterm-terminal/releases/latest/download/weterm-linux-x86_64.AppImage) |

Todas las versiones, con sus sumas de comprobación, están en [Releases](https://github.com/weto91/weterm-terminal/releases). weterm avisa cuando hay una nueva.

### La primera vez que lo abras

weterm aún no lleva una firma de pago, así que hay que dar un paso más:

- **Windows:** «Más información» → «Ejecutar de todas formas».
- **Linux (AppImage):** antes hay que darle permiso para ejecutarse.

  ```bash
  chmod +x weterm-linux-x86_64.AppImage
  ```

## Qué hace

### Todas las conexiones en un sitio

SSH, Telnet, puerto serie, FTP, VNC, RDP y consolas de tu equipo, y [NoMachine](https://www.nomachine.com) con su propio programa. En carpetas, con etiquetas y colores; se cambian muchas a la vez y una carpeta entera se abre con un clic.

¿Vienes de otro programa? weterm trae tus sesiones de **MobaXterm, PuTTY, KiTTY, WinSCP, FileZilla, mRemoteNG, WindTerm, OpenSSH** y de archivos `.rdp`.

### Tus archivos, al lado del terminal

Al conectar, los archivos del servidor salen solos, por la misma conexión. Se arrastran en los dos sentidos, se les cambian los permisos y el dueño, o se editan en el editor propio, que conoce el lenguaje, completa el código y avisa si otra persona ha cambiado el archivo. La lista es una tabla: se ordena, se eligen sus columnas y cada una mide lo que quieras.

### Pega tus apuntes y ejecútalos uno a uno

Tienes diez comandos en tus apuntes. Los pegas todos y el tercero se come el resto. weterm los ejecuta **línea a línea**: cada uno espera a que acabe el anterior y, si uno falla, para y te deja decidir.

<img src="images/line-by-line.png" alt="Una lista de comandos que se ejecuta línea a línea: tres hechos, uno ha fallado y otro espera">

### Contraseñas que no hay que escribir

Las guarda un almacén cifrado, y conectar no pregunta nada. También las pone al escribir `ssh`, `scp` o `ftp` en una consola de tu equipo. Van y vienen de **Bitwarden** o de tu propio **Vaultwarden**. Y si tienes la misma guardada veinte veces, fusiónalas en una: tus sesiones no lo notan.

<img src="images/credentials.png" alt="La ventana de credenciales, con las repetidas juntas para fusionarlas">

### Túneles que se entienden

Locales, remotos y SOCKS, sobre un dibujo de por dónde va cada cosa. Pueden arrancar con weterm y vuelven solos si se cortan.

<img src="images/tunnels.png" alt="Un túnel dibujado, desde este equipo hasta una base de datos que está detrás de un servidor">

### Y además

- **El servidor de un vistazo:** procesador, memoria, disco, red y latencia, abajo. Al pulsar en uno salen comandos para mirarlo, solo los que ese servidor tiene.
- **Resaltado** de errores, avisos y direcciones en cualquier salida, y sintaxis de 25 lenguajes. Nunca cambia los colores que haya puesto un programa.
- **Herramientas de red:** buscar equipos, escanear puertos, capturar paquetes y encender un servidor HTTP, FTP, TFTP, SSH, NFS, VNC, DNS, Syslog, NTP o iperf3.
- **Scripts** que preguntan antes de ejecutarse, **macros**, comandos rápidos, paneles divididos, escribir en muchos terminales a la vez y un panel de **Git** para el proyecto en el que estés.
- **SSH como debe ser:** claves, agente, segundo factor, servidores de salto, proxies SOCKS y HTTP, X11 y reconexión sola.
- **Pestañas en grupos,** con nombre y color, que se pliegan con un clic.
- **Con WetNotes,** en Windows: tus sesiones y sus archivos, dentro de WetNotes, con weterm conectando por detrás. Las contraseñas no salen de weterm. Apagado hasta que lo enciendas y lo aceptes.
- **A tu manera:** nueve temas y uno con tus colores, una barra de iconos con lo que elijas y todos los atajos se pueden cambiar. En español e inglés.
- **Todo se explica:** deja el ratón encima de cualquier cosa y dice qué es y qué hace.

<img src="images/themes.png" alt="Los ajustes de aspecto, con los temas">

## Primeros pasos

1. Pulsa **+** y elige el tipo de sesión. En SSH basta con el servidor y el usuario: puedes pegar `usuario@servidor:puerto` de una vez.
2. Acepta la huella del servidor y escribe la contraseña. weterm ofrece guardarla.
3. La próxima vez es un clic en **Mis sesiones**.

¿No sabes dónde está algo? `Ctrl+Mayús+P` encuentra cualquier función por su nombre.

## Tus datos son tuyos

- Sin cuenta y sin telemetría. Lo único que weterm pregunta por su cuenta a internet es si hay una versión nueva, y se puede apagar.
- Las contraseñas se cifran en tu equipo (Argon2id y XChaCha20-Poly1305). Si olvidas la maestra, nadie puede recuperarlas.
- En el archivo de sesiones nunca hay contraseñas: puedes copiarlo donde quieras.

Con detalle: [política de privacidad](PRIVACY.es.md).

## Quizá también necesites

| Para | En | Qué |
|---|---|---|
| Capturar paquetes | Windows | [Npcap](https://npcap.com): weterm lo descarga y abre su instalador |
| Ver programas gráficos de un servidor (X11) | Windows | Un servidor X, como [VcXsrv](https://github.com/marchaesen/vcxsrv) |
| Sesiones de NoMachine | Cualquiera | [NoMachine](https://www.nomachine.com/download) |

## ¿Algo falla, o falta?

[Cuéntalo aquí](https://github.com/weto91/weterm-terminal/issues/new), en español o en inglés. Di qué sistema usas, tu versión (*Ayuda › Acerca de weterm*) y qué estabas haciendo. No pongas contraseñas ni los nombres de tus servidores.

En este repositorio están las descargas, esta documentación y las incidencias, no el código.

## Licencia

[MIT con autoría a la vista](LICENSE): úsalo, cámbialo y compártelo para lo que quieras, también para venderlo. Si lo metes, entero o en parte, en otra aplicación, esa aplicación tiene que enseñar mi nombre, **Álvaro Rubio Adán**, y un enlace a este repositorio.

## Hecho con

[Tauri](https://tauri.app) y [Rust](https://www.rust-lang.org), [Solid](https://www.solidjs.com), [alacritty_terminal](https://github.com/alacritty/alacritty), [xterm.js](https://xtermjs.org), [russh](https://github.com/Eugeny/russh), [IronRDP](https://github.com/Devolutions/IronRDP), [noVNC](https://novnc.com), [CodeMirror](https://codemirror.net), iconos de [Lucide](https://lucide.dev) y las letras JetBrains Mono e IBM Plex Sans. La forma de trabajar debe mucho a [WindTerm](https://github.com/kingToolbox/WindTerm) y [MobaXterm](https://mobaxterm.mobatek.net); el código, los iconos y el aspecto son propios. Cada componente conserva su licencia: [THIRD-PARTY.txt](THIRD-PARTY.txt).
