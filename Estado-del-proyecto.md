# Estado del proyecto

## Objetivo

Ayudar a llevar el control de ingresos, gastos, presupuestos y metas de ahorro mediante una aplicación web accesible desde computador o móvil.

## Alcance implementado

- Registro e inicio de sesión.
- Categorías y movimientos de ingresos y gastos.
- Historial, filtros y resumen.
- Presupuestos mensuales con alertas del 80 % y 100 %.
- Metas de ahorro con aportes validados contra el balance disponible.
- Reportes descargables PDF y Excel.
- Interfaz responsive y API Express.
- SQLite, Docker Compose, chequeo de salud y respaldo autenticado.
- Blueprint Render para URL HTTPS y almacenamiento persistente.

## Puesta en marcha

Desarrollo: Node.js 22.5+, `npm ci`, `npm start`. Docker: configura `.env` desde `.env.example` y ejecuta `docker compose up -d --build`. URL pública: crear el Blueprint Render del repositorio y confirmar el disco persistente.

## Operación y próximos pasos

Guardar fuera del servicio copias de respaldo regulares y probar restauraciones. Rotar las claves desde el entorno del proveedor. Verificar `/api/health` después de publicar. Próximas mejoras posibles: respaldos programados, migraciones versionadas, pruebas automatizadas y una base compartida si se requieren varias instancias.
