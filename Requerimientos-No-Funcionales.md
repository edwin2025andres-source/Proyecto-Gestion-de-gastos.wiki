# Requerimientos no funcionales

Los siguientes requisitos convierten los atributos de calidad en criterios que se pueden verificar. Los tiempos de respuesta se miden desde que el servidor recibe la petición hasta que envía la respuesta, con la base de datos disponible.

## Requisitos y criterios de aceptación

| ID | Atributo | Requerimiento verificable | Verificación | Prioridad |
|---|---|---|---|---|
| RNF01 | Rendimiento | En el entorno de referencia, al menos el 95 % de las operaciones de registrar, editar o consultar movimientos y de generar el resumen deben responder en **2 segundos o menos**, con **5.000 movimientos** almacenados y **10 solicitudes simultáneas**. | Ejecutar una prueba de carga y revisar el percentil 95 de duración de las respuestas de la API. | Alta |
| RNF02 | Seguridad | Las contraseñas se almacenan únicamente como hash con bcrypt (coste mínimo 12); no se registran ni se devuelven en respuestas. Toda ruta con datos privados exige un JWT válido y restringe las consultas al usuario autenticado. En producción, el secreto JWT debe provenir de una variable de entorno aleatoria de al menos 32 caracteres y el acceso debe usar HTTPS. | Inspeccionar la base y las respuestas; probar acceso sin token, con token inválido y entre dos cuentas; revisar configuración de producción. | Alta |
| RNF03 | Adaptabilidad y usabilidad | Las pantallas principales (inicio de sesión, resumen, movimientos, presupuestos y reportes) deben poder usarse a **360×740 px**, **768×1024 px** y **1366×768 px**, sin desplazamiento horizontal de la página ni controles cortados. | Revisar esas resoluciones en móvil, tableta y escritorio; recorrer los formularios y la navegación. | Alta |
| RNF04 | Disponibilidad | En una publicación estable, la disponibilidad mensual objetivo es de **99 %**, excluyendo mantenimientos anunciados con al menos 24 horas. Se calcula con una comprobación HTTP cada 5 minutos; se considera caída si el endpoint de salud falla en 2 comprobaciones consecutivas. | Consultar el registro mensual del monitor y el historial de mantenimiento. | Media |
| RNF05 | Usabilidad | Desde el resumen, un usuario debe poder registrar un gasto en **3 acciones o menos** (abrir formulario, completar y guardar); los campos obligatorios deben indicar errores comprensibles antes de enviar datos inválidos. | Observación de una tarea con un usuario nuevo y revisión de validaciones con datos vacíos, monto cero y categoría no válida. | Alta |
| RNF06 | Mantenibilidad | Cada módulo debe mantener separadas las responsabilidades de autenticación, movimientos, categorías, presupuestos, metas y reportes. Un cambio en una regla de un módulo no debe exigir modificar la persistencia de módulos ajenos; las rutas y variables de configuración deben quedar documentadas. | Revisión del cambio frente a la historia asociada y comprobación de que el README/wiki describen el comportamiento y la configuración. | Media |
| RNF07 | Capacidad | Con **20 sesiones simultáneas** y **10.000 movimientos en total**, al menos el 95 % de las consultas de resumen e historial debe responder en **3 segundos o menos** en el entorno de referencia. Si se supera este umbral, se debe revisar el motor de base de datos y el alojamiento antes de ampliar usuarios. | Prueba de carga con datos de prueba y medición del percentil 95. | Media |
| RNF08 | Confiabilidad y respaldo | Debe existir una copia recuperable de `data/fincontrol.sqlite` de máximo **24 horas de antigüedad**, guardada fuera de la carpeta de ejecución. Una restauración de prueba debe recuperar cuentas y movimientos en **4 horas o menos**; antes de una migración también debe crearse una copia. | Revisar fecha y ubicación de la copia; restaurar una copia en una carpeta temporal y comprobar cuentas, categorías y movimientos. | Alta |

## Condiciones de aplicación

- La aplicación implementada utiliza **Node.js, Express y SQLite local**. La base activa se encuentra en `data/fincontrol.sqlite`; el repositorio no contiene los datos de las cuentas.
- RNF01 y RNF07 son objetivos de aceptación que deben medirse en el entorno señalado; no representan resultados de pruebas ya ejecutadas.
- RNF04 solo se puede garantizar en un alojamiento estable con monitorización. El acceso mediante el Mac del desarrollador y un Quick Tunnel de Cloudflare depende de que ambos permanezcan encendidos y **no ofrece por sí solo** un 99 % de disponibilidad.
- RNF02 exige configuración adicional antes de publicar en producción: el secreto JWT de desarrollo no debe utilizarse en un despliegue y el alojamiento debe proporcionar HTTPS.
- RNF08 define una meta de respaldo. La copia debe realizarse manualmente mientras la aplicación use la base local, o automatizarse al desplegarla en un servicio con almacenamiento persistente.

## Relación con las historias de usuario

| Historias | Requisitos relacionados |
|---|---|
| HU001 | RNF02, RNF03 |
| HU002–HU003 | RNF01, RNF02, RNF03, RNF05 |
| HU004–HU006 | RNF01, RNF02, RNF06, RNF07 |
| HU007–HU009 | RNF01, RNF02, RNF03, RNF07, RNF08 |
| HU010 | RNF01, RNF02, RNF06, RNF08 |
