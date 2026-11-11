# Despliegue Docker y Render

## Docker Compose

Requiere Docker Desktop/Engine y Compose v2.

1. Copia `.env.example` a `.env`.
2. Sustituye `JWT_SECRET` y `BACKUP_TOKEN` por secretos aleatorios distintos (en macOS/Linux: `openssl rand -hex 32`).
3. Inicia con `docker compose up -d --build`.
4. Abre `http://localhost:3000`; verifica `/api/health`.

Compose conserva los datos en el volumen `fincontrol_data`, montado en `/app/data`. `docker compose down` conserva el volumen. `docker compose down -v` borra la base.

## URL pública con Render

1. Sube el commit de despliegue a GitHub.
2. En Render, crea un Blueprint y selecciona este repositorio.
3. Confirma el recurso `fincontrol` y espera el build Docker.
4. El Blueprint genera `JWT_SECRET` y `BACKUP_TOKEN`, revisa `/api/health` y monta un disco persistente de 1 GB en `/app/data`.
5. Abre la dirección HTTPS asignada por Render.

El Blueprint configura el plan de entrada `0.5c-512mb` y un disco persistente. Render requiere un servicio de pago para montar discos; el servicio con disco queda limitado a una instancia. Verifica el precio vigente en el panel antes de crear el servicio. El disco no sustituye a respaldos externos.

## Descargar la base de datos

La ruta `GET /api/backup` requiere `BACKUP_TOKEN` como Bearer token. No pases la clave en la URL.

```sh
export BACKUP_TOKEN='tu-token-de-respaldo'
curl --fail --show-error \
  -H "Authorization: Bearer $BACKUP_TOKEN" \
  "https://TU-SERVICIO.onrender.com/api/backup" \
  --output fincontrol.sqlite
```

En Compose, usa `http://localhost:3000/api/backup`. Se genera una copia coherente con SQLite mediante `VACUUM INTO`, aun si hay escrituras concurrentes. Puedes verificarla con `sqlite3 fincontrol.sqlite 'PRAGMA integrity_check;'`; el resultado debe ser `ok`.

## Restauración y mantenimiento

Detén el servicio antes de reemplazar su archivo `data/fincontrol.sqlite` por un respaldo. En Compose, `docker compose down`, coloca el respaldo en `data/fincontrol.sqlite` y ejecuta `docker compose up -d`. En un servicio alojado, usa un método de administración que escriba en el disco montado y mantenga permisos correctos. Guarda respaldos cifrados fuera del proveedor y prueba la restauración periódicamente.

`docker compose ps` muestra la salud; `docker compose logs -f fincontrol` permite revisar errores. Si el servidor inicia en producción, pero no tiene `JWT_SECRET`, rechazará arrancar.
