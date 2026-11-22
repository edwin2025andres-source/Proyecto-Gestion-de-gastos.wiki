# FinControl · Gestión de gastos personales

## Contexto del proyecto

| Aspecto | Descripción |
|---|---|
| Problemática | Muchas personas no llevan un control claro de sus ingresos y gastos, lo que dificulta identificar en qué se va el dinero, cumplir metas de ahorro o detectar gastos innecesarios. |
| Solución | Aplicación web responsive para registrar ingresos y gastos, organizarlos, definir presupuestos y metas de ahorro, consultar reportes y exportar movimientos. |
| Usuarios | Personas que desean organizar sus finanzas personales. Cada cuenta accede a sus propios datos. |
| Plataforma | Interfaz web para escritorio y móvil, API Node.js/Express, SQLite local y PostgreSQL alojado. |
| Estado | Funciones HU001–HU010 implementadas; Docker local disponible y despliegue público gratuito operativo en Render + Neon. |

## Sitio publicado

**Aplicación:** [https://fincontrol-i46e.onrender.com](https://fincontrol-i46e.onrender.com)  
**Estado:** el chequeo GET /api/health responde con estado ok y PostgreSQL conectada.

La base alojada es PostgreSQL en Neon. Render Free puede suspender el servicio por inactividad y la primera visita tras la suspensión tarda más. Los datos permanecen en la base Neon, dentro de sus cuotas gratuitas.

## Funciones implementadas

- Registro, autenticación y administración de sesión.
- Categorías y movimientos de ingresos/gastos.
- Resúmenes, historial y filtros.
- Presupuestos mensuales y alertas al 80 % y 100 %.
- Metas de ahorro y aportes.
- Exportación PDF y Excel.
- Persistencia SQLite local o PostgreSQL alojado, contenedor Docker y descarga de respaldos protegida por clave.

## Grupo de trabajo

| Miembro | Código | Rol |
|---|---|---|
| Edwin Andrés Díaz Ramírez | 2220241114 | Desarrollo full-stack |

## Código y ejecución

Repositorio: [Proyecto-Gestion-de-gastos](https://github.com/edwin2025andres-source/Proyecto-Gestion-de-gastos). Requiere Node.js 22.5+ o Docker Compose v2. Para Docker local: copia .env.example a .env, reemplaza los secretos e inicia con docker compose up -d --build. Render sincroniza los cambios publicados en la rama main.

## Páginas de la Wiki

| Página | Contenido |
|---|---|
| [Listado de historias de usuario](Listado-HU) | HU001–HU010 |
| [HU001](HU001), [HU002](HU002), [HU003](HU003), [HU004](HU004), [HU005](HU005), [HU006](HU006), [HU007](HU007), [HU008](HU008), [HU009](HU009), [HU010](HU010) | Detalle de historias de usuario |
| [Requerimientos no funcionales](Requerimientos-No-Funcionales) | Atributos de calidad |
| [Diagrama de clases](Diagrama-Clases), [Diagrama de secuencias](Diagrama-Secuencias) | Diseño del sistema |
| [User Flow](User-Flow), [MockUps](MockUps) | Flujo y prototipos |
| [Herramientas](Herramientas) | Tecnologías y arquitectura |
| [Despliegue Docker y Render](Despliegue-Docker-y-Render) | Publicación, URL y persistencia |
| [Arquitectura y datos](Arquitectura-y-datos) | API, SQLite, autenticación y respaldos |
| [Estado del proyecto](Estado-del-proyecto) | Alcance actual y mantenimiento |
| [Estimación de costos](Estimacion-de-Costos), [Gestión de riesgos](Gestion-de-Riesgos) | Planificación y operación |

## Entrega final

- La documentación de instalación está en el README del [repositorio](https://github.com/edwin2025andres-source/Proyecto-Gestion-de-gastos#readme).
- [Arquitectura del software y diagrama Mermaid](https://github.com/edwin2025andres-source/Proyecto-Gestion-de-gastos/blob/main/docs/ARQUITECTURA.md).
- [Pruebas automatizadas y verificación manual](https://github.com/edwin2025andres-source/Proyecto-Gestion-de-gastos/blob/main/docs/PRUEBAS.md).
- [Presentación final](https://github.com/edwin2025andres-source/Proyecto-Gestion-de-gastos/tree/main/Entregables%20Finales).
- El cronograma del proyecto está en [GitHub Projects](https://github.com/users/edwin2025andres-source/projects/1).
