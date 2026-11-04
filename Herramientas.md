# Herramientas y arquitectura implementadas

Esta página describe las tecnologías usadas en la versión actual de FinControl. Se actualiza para mantener la documentación alineada con el código del repositorio.

| Capa / necesidad | Herramienta | Uso en el proyecto |
|---|---|---|
| Interfaz | HTML, CSS y JavaScript | Interfaz web sin framework frontend; incluye diseño responsive para escritorio, tableta y móvil. |
| Servidor y API | Node.js + Express | Sirve los archivos web y expone rutas REST para autenticación, movimientos, categorías, presupuestos, alertas, metas y reportes. |
| Base de datos | SQLite (`node:sqlite`) | Guarda los datos localmente en `data/fincontrol.sqlite`, con claves foráneas e índices. |
| Autenticación | bcryptjs + JSON Web Token | Hash de contraseñas y token de sesión para proteger las rutas privadas. En producción requiere un secreto JWT fuerte y HTTPS. |
| Reportes | PDFKit + ExcelJS | Genera descargas PDF y Excel con los movimientos del período seleccionado. |
| Control de versiones y wiki | Git + GitHub | Mantiene el código y la documentación versionados. La Wiki vive en un repositorio separado asociado al proyecto. |
| Desarrollo | Visual Studio Code + npm | Edición del código e instalación de dependencias declaradas en `package.json`. |
| Acceso remoto temporal | Cloudflare Quick Tunnel (opcional) | Permite acceder desde Internet al servidor local mientras el Mac y el túnel estén encendidos. No es un despliegue permanente. |

## Entorno y despliegue

- En desarrollo, el servidor se inicia con `npm start` y escucha en el puerto configurado por `PORT` (3000 por defecto).
- La base SQLite está en disco local. No se debe guardar la base de usuarios en GitHub; el archivo está excluido por `.gitignore`.
- Para una publicación estable se necesita un servicio que ejecute Node.js, use HTTPS y conserve el directorio de datos mediante almacenamiento persistente. Si se migra a otra base de datos o framework, esta página y los diagramas deben actualizarse.
