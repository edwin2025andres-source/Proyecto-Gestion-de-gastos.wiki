# Herramientas y arquitectura implementadas

Esta página describe las tecnologías usadas en la versión actual de FinControl. Se actualiza para mantener la documentación alineada con el código del repositorio.

| Capa / necesidad | Herramienta | Uso en el proyecto |
|---|---|---|
| Interfaz | HTML, CSS y JavaScript | Interfaz web sin framework frontend; incluye diseño responsive para escritorio, tableta y móvil. |
| Servidor y API | Node.js 22 + Express | Sirve los archivos web y expone rutas REST para autenticación, movimientos, categorías, presupuestos, alertas, metas, reportes y respaldos. |
| Base de datos | SQLite (`node:sqlite`) | Guarda los datos localmente en `data/fincontrol.sqlite`, con claves foráneas e índices. |
| Autenticación | bcryptjs + JSON Web Token | Hash de contraseñas y token de sesión para proteger las rutas privadas. En producción requiere un secreto JWT fuerte y HTTPS. |
| Reportes | PDFKit + ExcelJS | Genera descargas PDF y Excel con los movimientos del período seleccionado. |
| Contenedores | Docker + Docker Compose v2 | Empaqueta el servidor, instala dependencias de producción y conserva SQLite en el volumen persistente `fincontrol_data`. |
| Hosting | Render Blueprint (Docker) | Ejecuta una instancia con HTTPS, chequeo `/api/health` y disco persistente en `/app/data`. |
| Respaldos | SQLite `VACUUM INTO` + `curl` | Descarga una copia consistente mediante `/api/backup`, protegida por `BACKUP_TOKEN`. |
| Control de versiones y wiki | Git + GitHub | Mantiene el código y la documentación versionados. La Wiki vive en un repositorio separado asociado al proyecto. |
| Desarrollo | Visual Studio Code + npm | Edición del código e instalación de dependencias declaradas en `package.json`. |

## Entorno y despliegue

- En desarrollo, ejecuta `npm ci` y `npm start`; el servidor escucha en `PORT` (3000 por defecto).
- Para Compose, configura `.env` desde `.env.example` y ejecuta `docker compose up -d --build`.
- En el contenedor, SQLite está en `/app/data`; Compose y Render montan almacenamiento persistente en esa ruta.
- La base, el `.env` y los reportes generados están excluidos de Git. Guarda respaldos fuera del repositorio.
- Render ofrece una URL HTTPS al publicar el Blueprint; el disco persistente requiere un plan de pago. Ejecutar Docker por sí solo en el computador no crea una URL pública permanente.
