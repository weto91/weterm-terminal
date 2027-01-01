# Lista de cambios

Lo que ha cambiado en cada versión de weterm. Read it in [English](CHANGELOG.md).

## 1.2.0

### Con WetNotes, en Windows

- Tus sesiones, con sus carpetas y colores, se ven en WetNotes, y desde allí puedes recorrer y editar los archivos de sus servidores. weterm conecta por detrás, sin abrir pestañas.
- Las contraseñas no salen de weterm. Si hay algo que preguntar, lo pregunta weterm y dice para qué es.
- Está apagado de fábrica: se enciende en Ajustes, en Conexiones. La primera vez hay que aceptarlo y comparar un código. Allí se ve a qué está conectado, y se le puede quitar el permiso al momento.

### Archivos de los servidores

- Al sustituir un archivo por FTP, el que había no se borra hasta que el nuevo está en su sitio.
- Los archivos sustituidos conservan también su dueño, si el servidor deja, y mientras se copian no los puede leer quien no podía leer el anterior.
- En algunos servidores FTP no salían los enlaces, ni los archivos que empiezan por un punto aunque se pidiera verlos. Ahora sí.

### Más claro

- weterm se abre una sola vez: si ya estaba abierto, abrirlo de nuevo lo pone delante.

## 1.0.3

### Más claro

- Icono nuevo: la W de papel de WetNotes, con el cursor de la consola al lado.

## 1.0.2

### Más claro

- Al pasar el ratón por los botones, el color cambia al momento. El fundido queda solo para lo que se abre: ventanas, menús y avisos.
- También se iluminan al pasar por encima los temas, los desplegables, los interruptores y los colores.

## 1.0.1

### Pestañas

- Las pestañas se juntan en grupos con nombre y color, que se pliegan con un clic y se mueven enteros. Se eligen varias con Ctrl, o se arrastran hasta el grupo.
- Cada pestaña suelta puede tener su propio color. Con «Recuperar pestañas al abrir», en Ajustes, los grupos y los colores vuelven con ellas.

### Colores e iconos

- Los scripts, las macros y los comandos rápidos pueden llevar un color. Y puede ser cualquiera, también en las sesiones y en los túneles.
- Los comandos de procesador, memoria, disco y red llevan un icono que dice lo que hace cada uno.

### Archivos

- Las listas de archivos son una tabla: con los permisos como en ls -l, y el usuario y el grupo. También se puede ver cuándo cambió cada uno.
- Se ordena por cualquier columna y se eligen con el botón derecho. Cada una mide lo que quieras, también el nombre: si no caben todas, hay una barra debajo.

### Más seguro al cambiar o borrar

- Al cambiar de nombre una sesión, las que pasan por ella siguen conectando.
- Antes de borrar una sesión, un script o una macro que se use en otro sitio, weterm dice en cuál. Quien pasara por esa sesión se queda con su dirección.
- Seguridad: un archivo de sesiones preparado con mala intención podía ejecutar una orden en tu equipo. Ahora lo importado llega siempre sin esas órdenes y con los túneles apagados.
- Lo que cambias en una sesión se ve en sus pestañas, también en otra ventana. Una dirección o una contraseña nuevas se usan al volver a conectar y al recuperar las pestañas.

### Más claro

- Los archivos del servidor y los de este equipo van sobre el fondo del terminal, y ya no se confunden con los menús.
- Las ventanas, los menús y los avisos aparecen con un fundido muy corto. Con el teclado, al momento.
- weterm se abre como lo dejaste: la ventana en su sitio y con su tamaño, y el panel izquierdo igual, también cerrado. Las ventanas de una sesión y del editor recuerdan su tamaño.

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
