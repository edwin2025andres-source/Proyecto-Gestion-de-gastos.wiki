# Arquitectura y datos

## Componentes

- `public/`: interfaz HTML, CSS y JavaScript responsive servida por Express.
- `server.js`: rutas REST, autenticación, lógica de presupuestos/metas y exportación.
- `node:sqlite`: almacena información en `data/fincontrol.sqlite`.
- `Dockerfile`: imagen Node.js 22 con dependencias de producción y chequeo de salud.
- `compose.yaml`: puerto, variables secretas y volumen persistente `fincontrol_data`.
- `render.yaml`: servicio Docker de una instancia con disco persistente en `/app/data`.

## Modelo

Las tablas principales son `users`, `categories`, `movements`, `budgets`, `goals` y `alerts`. Las relaciones y los índices se crean al inicio mediante sentencias idempotentes `CREATE TABLE/INDEX IF NOT EXISTS`; las claves foráneas están activas.

## Seguridad

JWT de siete días firmado por `JWT_SECRET`; contraseñas con hash bcrypt. Las rutas privadas limitan consultas por el usuario autenticado. En producción, el servidor exige `JWT_SECRET`. `/api/backup` exige `BACKUP_TOKEN` independiente y descarga una copia SQLite consistente generada con `VACUUM INTO`. Usa HTTPS y no guardes secretos ni bases de datos en GitHub.

## Persistencia y escala

El contenedor es reemplazable; la base está en el volumen/disco externo montado en `/app/data`. No escales a varias instancias compartiendo el mismo archivo SQLite. Para concurrencia de múltiples instancias, evalúa una base de datos compartida y migraciones de esquema versionadas.
