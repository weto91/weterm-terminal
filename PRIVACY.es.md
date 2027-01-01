# Política de privacidad de weterm

Última actualización: 1 de enero de 2027. Read it in [English](PRIVACY.md).

**En corto:** weterm no recoge nada sobre ti. No hay cuenta, ni telemetría, ni anuncios, y su autor no recibe ningún dato tuyo.

## Qué guarda, y dónde

Todo se queda en tu equipo:

- Tus sesiones, ajustes, scripts, macros y el historial de comandos.
- Tus contraseñas, solo si las guardas, en un almacén cifrado (Argon2id y XChaCha20-Poly1305).
- Las huellas de los servidores en los que has confiado.
- Las grabaciones, capturas e imágenes, solo cuando las pides y donde tú elijas.

Puedes borrar cualquiera de ellas en weterm. Si lo tienes de la Microsoft Store, al desinstalarlo se borran también sus datos. Si no, borra la carpeta `io.github.weto91.weterm` de la carpeta de ajustes de tu usuario.

## Con quién se conecta

- **Tus servidores:** los que tú le digas, con el usuario y la contraseña que le des para cada uno.
- **GitHub,** al abrirse, para ver si hay una versión nueva. No envía nada sobre ti, aunque GitHub ve tu dirección IP, como en cualquier visita. Se apaga en *Ajustes › Funciones*. La versión de la Microsoft Store no lo hace: la actualiza la propia Store.
- **Bitwarden o tu propio Vaultwarden,** solo si lo conectas, para traer o llevar credenciales.
- **npcap.com,** solo si le pides que instale Npcap para capturar paquetes.

Además, en Windows, **WetNotes** (del mismo autor) puede ver tus sesiones (nombre, carpeta, color, dirección, puerto y usuario) y leer, cambiar y borrar los archivos de esos servidores, con weterm conectando por él. Solo si enciendes esa conexión en Ajustes y la aceptas. Entre los dos programas todo se queda en tu equipo, WetNotes no recibe contraseñas ni claves, y puedes quitarle el permiso cuando quieras.

weterm pinta su ventana con Microsoft Edge WebView2, una pieza de Windows a la que se aplica la [declaración de privacidad de Microsoft](https://privacy.microsoft.com/privacystatement). Si descargas weterm de la Microsoft Store, de esa descarga se encarga Microsoft, con la misma declaración.

## Cambios y preguntas

Si esta política cambia, la nueva se publicará aquí con su fecha. Para cualquier pregunta, [abre una incidencia](https://github.com/weto91/weterm-terminal/issues/new); no pongas datos personales, porque son públicas.
