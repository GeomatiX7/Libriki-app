# Libriki

Tu biblioteca personal en 3D para leer y escribir: libros, cómics, manga y revistas en una estantería que puedes recorrer, con un lector propio y un taller para escribir. Todo se guarda en tu equipo: sin cuentas, sin nube y sin publicidad.

Este repositorio solo contiene los **instaladores y las actualizaciones** de Libriki. El código fuente es privado.

[Descargar para Windows](../../releases/latest) · [Cambios](CAMBIOS.md) · [Privacidad](PRIVACIDAD.md) · [Licencia](LICENSE.txt) · [Avisos de terceros](AVISOS-DE-TERCEROS.txt)

## Descargar

Ve a [Versiones](https://github.com/GeomatiX7/Libriki-app/releases/latest) y elige:

- **Libriki-Setup-x.y.z.exe**: el instalador para Windows de 64 bits. Una vez instalado, Libriki te avisa cuando hay una versión nueva y la instala con un par de clics.
- **Libriki-Portable-x.y.z.exe**: no se instala; se abre desde cualquier carpeta o memoria USB. No se actualiza: para tener la versión nueva, descárgala otra vez.

Descarga Libriki **solo** desde esa página, nunca de un espejo ni de un enlace que te envíen. Si quieres comprobar que el archivo es el publicado, en PowerShell, en la carpeta donde lo descargaste:

```powershell
Get-FileHash .\Libriki-Setup-<versión>.exe -Algorithm SHA256
```

y compara el resultado con el SHA-256 que trae esa versión en sus notas.

Libriki todavía no está firmado digitalmente, así que Windows puede mostrar «Windows protegió su PC» al abrir el instalador o el portable. Si los descargaste de esta página, pulsa «Más información» y luego «Ejecutar de todas formas». En Windows 11, si el Control inteligente de aplicaciones está activado, puede bloquearlos sin ofrecer esa opción.

## Actualizaciones

La copia instalada pregunta a este repositorio, poco después de abrirse y luego cada 6 horas mientras siga abierta, si hay una versión nueva. La pregunta no lleva nada de tu biblioteca ni de tus lecturas; como en cualquier conexión a internet, GitHub ve tu dirección IP. La versión nueva no se descarga hasta que lo pides, y cada descarga se comprueba con la huella SHA-512 publicada junto al instalador antes de instalarse. Puedes apagar la búsqueda automática en Ajustes › Acerca de › Actualizaciones. Más detalles en [Privacidad](PRIVACIDAD.md).

## Licencia

Libriki es gratuito, pero no de código abierto: puedes usarlo gratis y compartir copias exactas del instalador o del portable, sin cobrar, sin modificarlas y junto con su licencia ([LICENSE.txt](LICENSE.txt)). Se ofrece tal cual, sin garantías. El texto completo también está dentro del programa (Ajustes › Acerca de).

© 2026 GeomatiX7
