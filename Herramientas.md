# Herramientas y arquitectura implementadas

Esta página describe la configuración actual de FinControl.

| Capa | Herramienta | Uso |
|---|---|---|
| Interfaz | HTML, CSS y JavaScript | Web responsive para escritorio, tableta y móvil. |
| API | Node.js 22 + Express | Autenticación, movimientos, categorías, presupuestos, alertas, metas, reportes y respaldos. |
| Base local | SQLite (`node:sqlite`) | Para desarrollo y Docker local, en `data/fincontrol.sqlite` o el volumen `fincontrol_data`. |
| Base alojada | PostgreSQL + `pg` | Se activa con `DATABASE_URL`; para el hosting gratuito se conecta a Neon Free. |
| Autenticación | bcryptjs + JSON Web Token | Contraseñas con hash y token para proteger rutas privadas. |
| Reportes | PDFKit + ExcelJS | Descargas PDF y Excel de movimientos. |
| Contenedores | Docker + Docker Compose v2 | Empaqueta el servicio local con almacenamiento persistente SQLite. |
| Hosting | Render Free | Web pública HTTPS con sistema de archivos efímero y reposo tras inactividad; PostgreSQL se aloja por separado. |
| Respaldos | `VACUUM INTO` / JSON + `curl` | `/api/backup` entrega SQLite local o JSON PostgreSQL con `BACKUP_TOKEN`. |
| Control de versiones | Git + GitHub | Repositorio y Wiki del proyecto. |

## Entorno y publicación

- Local: `npm ci` y `npm start`; si `DATABASE_URL` no está definida, usa SQLite.
- Docker: copia `.env.example` a `.env` y ejecuta `docker compose up -d --build`.
- Render Free: configura el Blueprint `render.yaml` y proporciona la URL de Neon como `DATABASE_URL`.
- Render Free puede dormir tras 15 minutos sin tráfico; la base Neon conserva datos dentro de sus cuotas gratuitas. Revisa los límites actuales de ambos servicios.
- `.env`, las bases de datos y los respaldos no se suben a GitHub.
