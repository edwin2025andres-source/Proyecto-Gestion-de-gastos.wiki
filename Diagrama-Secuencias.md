# Diagrama de secuencia: registrar un gasto y evaluar alertas

El diagrama representa el flujo de la **HU002** junto con la comprobación de presupuestos de la **HU006**. La alerta se crea solo si hay presupuesto activo para la categoría y sus alertas están habilitadas.

```mermaid
sequenceDiagram
    actor U as Usuario
    participant UI as Interfaz web
    participant API as API Express
    participant AUTH as Middleware JWT
    participant MOV as Ruta de movimientos
    participant DB as SQLite
    participant PRES as Comprobación de presupuesto

    U->>UI: Completa monto, categoría, fecha y descripción
    UI->>UI: Valida campos requeridos y monto mayor que cero
    U->>UI: Selecciona Guardar
    UI->>API: POST /api/movements + token JWT
    API->>AUTH: Verifica token y obtiene user_id
    alt Token inválido o vencido
        AUTH-->>UI: 401 Inicia sesión para continuar
    else Token válido
        AUTH->>MOV: Continúa con usuario autenticado
        MOV->>DB: Busca categoría propia con tipo gasto
        DB-->>MOV: Categoría válida o resultado vacío
        alt Monto o categoría no válidos
            MOV-->>UI: 400 Error de validación
            UI-->>U: Muestra el mensaje y conserva el formulario
        else Datos válidos
            MOV->>DB: Inserta movimiento asociado al usuario
            DB-->>MOV: id del movimiento creado
            MOV->>PRES: checkBudget(user_id, category_id, mes)
            PRES->>DB: Consulta presupuesto y suma de gastos del mes
            DB-->>PRES: Límite, gasto acumulado y estado de alertas
            alt Se alcanza 80 % o 100 % y alertas habilitadas
                PRES->>DB: Inserta alerta única para categoría, mes y umbral
                DB-->>PRES: Alerta guardada
            else No se alcanza umbral o alertas deshabilitadas
                PRES-->>MOV: No crea alerta
            end
            MOV-->>API: Movimiento registrado
            API-->>UI: 201 id del movimiento
            UI->>API: GET /api/summary y GET /api/alerts
            API->>DB: Consulta resumen y alertas del usuario
            DB-->>API: Datos actualizados
            API-->>UI: Resumen y alertas
            UI-->>U: Actualiza pantalla y confirma el registro
        end
    end
```

## Participantes

| Participante | Responsabilidad |
|---|---|
| Usuario | Ingresa la información del gasto y confirma el registro. |
| Interfaz web | Valida campos básicos, envía la petición autenticada y actualiza la vista. |
| API Express | Recibe las rutas HTTP y devuelve códigos de estado y datos JSON. |
| Middleware JWT | Valida el token y determina el usuario propietario de los datos. |
| Ruta de movimientos | Comprueba tipo, monto y pertenencia de la categoría; guarda el movimiento. |
| SQLite | Persiste cuentas, categorías, movimientos, presupuestos y alertas. |
| Comprobación de presupuesto | Compara el gasto acumulado con los umbrales 80 % y 100 %. |

> La ruta `/api/movements` guarda el gasto y ejecuta `checkBudget`; el resumen y las alertas se consultan al volver a cargar los datos de la interfaz.
