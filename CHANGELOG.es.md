# Lista de cambios

Lo que ha cambiado en cada versión de weterm. Read it in [English](CHANGELOG.md).

## 1.0.0 · La primera para todos

### Nuevo

- Para Windows y Linux, y desde ahora en un repositorio público.
- Una lista de comandos se ejecuta línea a línea: cada una espera a que acabe la anterior, para si una falla y no se come las respuestas. Se puede pausar, repetir o ir de una en una, en uno o en varios terminales.
- Los scripts, las macros y los comandos rápidos se ordenan en carpetas, arrastrándolos o desde su menú.
- Git va detrás de la consola: su panel sale al entrar en la carpeta de un proyecto.

### Más claro

- Lo que no se puede usar en un menú sale apagado, y dice qué le falta.
- El explorador sale solo con un servidor delante, con las transferencias entre sus iconos. En la barra lateral queda lo que se usa con el terminal.
- Los temas tienen nombres de una palabra: Clásico, Nieve, Niebla, Neón, Lavanda, Ocaso, Tierra, Océano y Bosque. Ocaso ya no tiene las ventanas azules.

### Arreglado

- El aviso de versiones nuevas funciona: antes miraba en un repositorio privado.

## 0.x · Alfa

### Sesiones

- Terminal local, SSH, Telnet, puerto serie, FTP, VNC, RDP y NoMachine, en carpetas, con etiquetas y colores.
- Cada sesión con sus pestañas: básico, avanzado, terminal, red y marcador.
- Conectar a través de un proxy SOCKS, HTTP, Telnet, una orden u otro servidor SSH.
- Programas gráficos del servidor (X11) y órdenes, scripts o macros al conectar.
- Ejecutar todas las de una carpeta, e importar y exportar, también desde MobaXterm, PuTTY y otros.
- Elegir varias con Ctrl o Mayús y editarlas a la vez: solo cambia lo que se toque.
- Las abiertas se distinguen en la lista, y las carpetas llevan el color que se quiera.
- Cada una en una pestaña o en su propia ventana.
- Reconexión sola cuando se corta.
- Lo que se guarda al conectar vuelve siempre: también la contraseña del proxy, la de una clave y la del servidor de salto.

### Terminal

- Pestañas, paneles divididos y escribir en varios a la vez.
- Los colores de MobaXterm, y resaltado de errores, avisos y direcciones, también en vim.
- Búsqueda, enlaces, sugerencias del historial y corrección de erratas.
- Grabar en un archivo solo lo que queda en pantalla, guardar lo que ha salido y capturas de imagen.
- Sintaxis automática según lo que se ve, o a elegir entre 25: shell, Cisco, Perl, SQL, Python, Go, Rust, PHP…
- Transferencias por ZMODEM.

### Archivos

- Explorador por SFTP y FTP que sale solo al conectar, con cola de transferencias. Crea archivos y carpetas en los dos lados.
- Permisos también para todo lo de dentro, dueño y grupo, y enlaces simbólicos.
- Arrastrar en los dos sentidos, también al Explorador de Windows.
- Editor propio en su ventana: reconoce el lenguaje, colorea, completa el código y señala errores.

### Seguridad

- Contraseñas en un almacén cifrado, que dice dónde se usa cada una. La maestra solo se pide para verlas o cambiarlas.
- Al escribir ssh, scp, sftp, ftp o telnet en una consola de aquí, la contraseña guardada se pone sola.
- Claves SSH: crearlas, ordenarlas y dejar que weterm elija la que funciona.
- Traer y llevar credenciales a Bitwarden o a tu propio Vaultwarden.
- Fusionar las repetidas sin que ninguna sesión lo note, cambiar varias a la vez y agruparlas.
- Importar y exportar las contraseñas, también en el formato de MobaXterm.
- Bloqueo de pantalla y comprobación de la huella del servidor.

### Red

- Túneles locales, remotos y proxy SOCKS sobre un dibujo, que se guardan y vuelven solos.
- Túneles por una sesión que ya está abierta.
- Servidores HTTP, FTP, TFTP, SSH, Telnet, NFS, VNC, iperf3, Syslog, DNS y NTP.
- Buscar equipos, escanear puertos y capturar paquetes.
- Recursos del servidor en la barra inferior. Al pulsarlos salen órdenes para mirarlos, solo las que ese servidor tiene.

### A medida

- Barra de iconos y atajos de teclado que se cambian al gusto, y cada icono del color que se quiera.
- Nueve temas, y otro con los cinco colores que tú elijas. En español e inglés.
- Todo explica qué es y qué hace al dejar el ratón encima.
- La ventana entera se agranda o se reduce.
- Scripts con formulario, macros, comandos rápidos y panel de Git.
- Modo concentración y pantalla completa.
