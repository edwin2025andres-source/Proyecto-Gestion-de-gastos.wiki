# Diagrama de clases

El modelo refleja las entidades persistidas por la aplicación. **Reporte no es una tabla ni una entidad guardada**: se construye bajo demanda con los movimientos del usuario y el rango solicitado. `ServicioReporte` representa la responsabilidad lógica atendida por las rutas `/api/summary` y `/api/export/:format`.

```mermaid
classDiagram
    class Usuario {
        +int id
        +string nombre
        +string correo
        +string password_hash
        +registrar()
        +iniciarSesion()
    }

    class Categoria {
        +int id
        +int user_id
        +string nombre
        +string tipo
        +string icono
        +string color
        +bool alertas_habilitadas
    }

    class Movimiento {
        +int id
        +int user_id
        +int category_id
        +string tipo
        +decimal monto
        +date fecha
        +string descripcion
        +crear()
        +editar()
        +eliminar()
    }

    class Presupuesto {
        +int id
        +int user_id
        +int category_id
        +string mes
        +decimal monto_limite
        +calcularConsumo()
    }

    class Alerta {
        +int id
        +int user_id
        +int category_id
        +string mes
        +int umbral
        +string mensaje
        +bool leida
        +marcarLeida()
    }

    class MetaAhorro {
        +int id
        +int user_id
        +string nombre
        +decimal monto_objetivo
        +decimal monto_ahorrado
        +date fecha_limite
        +registrarAporte()
    }

    class Reporte {
        +date desde
        +date hasta
        +decimal total_ingresos
        +decimal total_gastos
        +decimal balance
        +resumenPorCategoria
    }

    class ServicioReporte {
        +generarResumen(usuario, desde, hasta)
        +exportarPDF(usuario, desde, hasta)
        +exportarExcel(usuario, desde, hasta)
    }

    class ExportadorPDF {
        +generar(reporte)
    }

    class ExportadorExcel {
        +generar(reporte)
    }

    Usuario "1" --> "0..*" Categoria : administra
    Usuario "1" --> "0..*" Movimiento : registra
    Usuario "1" --> "0..*" Presupuesto : define
    Usuario "1" --> "0..*" MetaAhorro : establece
    Usuario "1" --> "0..*" Alerta : recibe
    Categoria "1" --> "0..*" Movimiento : clasifica
    Categoria "1" --> "0..*" Presupuesto : limita
    Categoria "1" --> "0..*" Alerta : origina
    Usuario "1" ..> "0..*" Reporte : solicita bajo demanda
    ServicioReporte ..> Usuario : valida propietario
    ServicioReporte ..> Movimiento : consulta por usuario y periodo
    ServicioReporte ..> Categoria : agrupa resultados
    ServicioReporte ..> Reporte : construye
    ExportadorPDF ..> Reporte : genera archivo
    ExportadorExcel ..> Reporte : genera archivo
```

## Relación de Reporte con el modelo

- Un usuario puede solicitar varios reportes, pero cada solicitud se calcula únicamente con sus movimientos y el período elegido.
- `ServicioReporte` consulta movimientos y categorías para construir el resultado `Reporte`; el resultado no se persiste en SQLite.
- Los exportadores PDF y Excel reciben el reporte calculado y producen una descarga. No alteran los movimientos ni el balance.
- La aplicación puede generar el resumen en `/api/summary` y exportar movimientos en `/api/export/pdf` o `/api/export/xlsx`.

## Notas del modelo

- `MetaAhorro` registra el acumulado en la meta. El aporte también se refleja como un movimiento de gasto de categoría **Ahorro**; no existe una tabla independiente de aportes.
- Los atributos corresponden a nombres conceptuales. En SQLite se usan las tablas `users`, `categories`, `movements`, `budgets`, `goals` y `alerts`.
