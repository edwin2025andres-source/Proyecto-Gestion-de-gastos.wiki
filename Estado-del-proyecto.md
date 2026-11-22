# Estado del proyecto

## Objetivo

Ayudar a organizar ingresos, gastos, presupuestos y metas de ahorro en una aplicación web para computador y móvil.

## Alcance implementado

- Registro e inicio de sesión, categorías y movimientos.
- Historial, filtros, resumen y presupuestos mensuales con alertas.
- Metas de ahorro y aportes asociados a movimientos.
- Reportes PDF/Excel e interfaz responsive.
- SQLite local en Docker con volumen persistente.
- Adaptador PostgreSQL para alojamiento público y respaldo protegido descargable.
- Blueprint Render conectado a Neon PostgreSQL.
- Interfaz con campana para alertas emergentes e indicador de navegación azul animado.
- Pruebas automatizadas para registro, inicio de sesión, metas, presupuestos y descarga de respaldo.

## Producción

La aplicación pública está activa en [https://fincontrol-i46e.onrender.com](https://fincontrol-i46e.onrender.com). El endpoint /api/health confirmó el estado ok y la conexión PostgreSQL.

El servicio web corre en Render Free y la base de datos persistente en Neon Free. Render puede dormir el servicio por inactividad; la primera visita después puede tardar más. Ambos proveedores imponen cuotas gratuitas sujetas a sus condiciones vigentes. Los datos no dependen del disco efímero de Render.

## Ejecución y respaldos

Desarrollo: Node.js 22.5+, npm ci, npm start. Docker: configura .env desde .env.example y ejecuta docker compose up -d --build.

El endpoint GET /api/backup entrega una exportación JSON de PostgreSQL. Requiere configurar BACKUP_TOKEN como Bearer token en Authorization. Descarga respaldos periódicamente y guárdalos en un lugar privado fuera de GitHub; incluyen datos financieros y hashes de contraseña. La guía completa está en [Despliegue Docker y Render](Despliegue-Docker-y-Render).

## Entrega final

- Guía de instalación: README del repositorio.
- Arquitectura: diagrama y componentes en `docs/ARQUITECTURA.md`.
- Pruebas: `npm test` ejecutó 1 suite aprobada, sin fallos; casos en `docs/PRUEBAS.md`.
- Presentación: `Entregables Finales/FinControl_Entrega_Final.pptx` en el repositorio.
- Cronograma: se gestiona en [GitHub Projects](https://github.com/users/edwin2025andres-source/projects/1), fuera de esta Wiki.

## Mantenimiento

Rota JWT_SECRET y BACKUP_TOKEN cuando sea necesario, comprueba /api/health tras cada despliegue y conserva copias descargadas de los datos. Mejoras futuras: restauración JSON automatizada, migraciones versionadas y respaldos programados.
