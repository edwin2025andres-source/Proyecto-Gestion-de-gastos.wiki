# Gestión de Riesgos
 
| ID | Riesgo | Probabilidad | Impacto | Nivel de riesgo | Plan de mitigación |
|---|---|---|---|---|---|
| R01 | Al ser un solo desarrollador, retrasos por enfermedad o falta de tiempo. | Media | Alto | Alto | Planificar con holgura y priorizar funcionalidades core primero (MVP). |
| R02 | Cambios en los requerimientos durante el desarrollo. | Media | Alto | Alto | Documentar requerimientos desde el inicio y controlar cambios. |
| R03 | Errores en el cálculo de presupuestos o balances. | Media | Alto | Alto | Pruebas unitarias sobre la lógica de cálculo antes de integrar. |
| R04 | Problemas de compatibilidad entre navegadores/dispositivos. | Media | Medio | Medio | Pruebas en distintos navegadores y tamaños de pantalla. |
| R05 | Pérdida de datos del usuario. | Baja | Alto | Medio | Respaldos periódicos de la base de datos (RNF08). |
| R06 | Vulnerabilidades de seguridad (acceso no autorizado a datos financieros). | Baja | Alto | Medio | Contraseñas cifradas, HTTPS y autenticación con JWT (RNF02). |
| R07 | Sobrecostos por exceder los límites de los planes gratuitos de hosting. | Baja | Medio | Bajo | Monitorear el uso de recursos y migrar de plan solo si es necesario. |
| R08 | Falta de retroalimentación oportuna de stakeholders. | Media | Medio | Medio | Programar validaciones periódicas con docente/usuarios simulados. |