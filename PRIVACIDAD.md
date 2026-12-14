# Privacidad · Privacy

*English below.*

**Vigente desde el 2026-12-13 (versión 0.2.0).**

Libriki guarda todo en tu equipo. No tiene cuentas ni servidores propios, y no recoge estadísticas, analítica ni telemetría. El autor no recibe ningún dato tuyo.

## Qué se guarda y dónde

- **Tus libros, fichas, notas, subrayados, escritos y ajustes** quedan en tu equipo: en `%APPDATA%\Libriki` o en la carpeta de biblioteca que elijas al empezar (se cambia en Ajustes › Biblioteca).
- **No van cifrados**, salvo las claves de las cuentas de IA que vincules, que Windows cifra para tu usuario. Para proteger tu biblioteca si te roban el equipo, activa el cifrado de dispositivo o BitLocker de Windows.
- **Las copias de seguridad** (Ajustes › Biblioteca) van donde las guardes y **no van cifradas**.
- **Desinstalar Libriki no borra tu biblioteca.** Si quieres borrarla, elimina esa carpeta.

## Cuándo se conecta a internet

| Función | A dónde se conecta | Qué recibe ese servicio | Cuándo |
|---|---|---|---|
| Buscar datos y portadas | Google Books, Open Library, AniList y MangaDex | Título, autor, ISBN, serie y tomo del libro (si el archivo no trae datos, el título sale de su nombre) | Al añadir libros o pedir datos, mientras esté encendida **Buscar datos en internet** |
| Comprobar la conexión | Google (`www.googleapis.com`) y Cloudflare (`www.cloudflare.com`) | Una petición vacía, sin datos tuyos | Al abrirse y antes de buscar |
| Buscar actualizaciones | GitHub (`github.com/GeomatiX7/Libriki-app/releases`) | Tu IP y la versión que pides | Poco después de abrirse y cada 6 horas, en la copia instalada, mientras esté encendida **Buscar actualizaciones solas** |
| Descargar una versión nueva | GitHub (`github.com` y `*.githubusercontent.com`) | Tu IP y el archivo que pides | Solo cuando pulsas «Descargar» |
| IA gratuita | Pollinations.ai | El nombre del archivo, sus metadatos y un fragmento de unos 1.000 caracteres; nunca el libro completo | Solo si la activas |
| IA con tu cuenta | OpenRouter | Lo que Ajustes › Análisis e IA te muestra antes de activarla | Solo si vinculas tu cuenta |
| Claude | Anthropic, a través de tu propia app de Claude | Lo que Claude lea de tu biblioteca, según lo que permitas | Solo si lo conectas en Ajustes › Claude; viene apagado |

**Para apagarlo:** en Ajustes › Acerca de › Privacidad, **Buscar datos en internet**; en Ajustes › Acerca de › Actualizaciones, **Buscar actualizaciones solas**. Con las dos apagadas, Libriki no se conecta por su cuenta.

Como en cualquier conexión a internet, cada servicio ve tu dirección IP y trata las peticiones según su propia política de privacidad.

## Contacto

Si tienes dudas, abre un *issue* en [github.com/GeomatiX7/Libriki-app](https://github.com/GeomatiX7/Libriki-app/issues).

---

# Privacy

**In effect since 2026-12-13 (version 0.2.0).**

Libriki keeps everything on your computer. It has no accounts and no servers of its own, and it collects no statistics, analytics or telemetry. The author receives none of your data.

- **Your books, records, notes, highlights, writing and settings** stay on your computer, in `%APPDATA%\Libriki` or in the library folder you choose at the start.
- **They are not encrypted**, except the keys of the AI accounts you link, which Windows encrypts for your user. Turn on Windows device encryption or BitLocker to protect them.
- **Uninstalling Libriki does not delete your library.**

Libriki goes online only for: book data and covers (Google Books, Open Library, AniList, MangaDex: title, author, ISBN, series and volume), a connection check (an empty request to Google and Cloudflare), the update check (GitHub: your IP and the version asked for), downloading a new version (only when you click «Descargar»), and the optional AI services (Pollinations.ai, OpenRouter, Claude), each only if you turn it on. Turning off «Buscar datos en internet» and «Buscar actualizaciones solas» stops Libriki from going online on its own.

Questions: open an issue at [github.com/GeomatiX7/Libriki-app](https://github.com/GeomatiX7/Libriki-app/issues).
