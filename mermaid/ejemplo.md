# Ejemplo de diagrama de flujo

```mermaid
flowchart LR
    Inicio([Inicio]) --> Recibir[Recibir solicitud]
    Recibir --> Validar{¿Solicitud válida?}
    Validar -->|Sí| Procesar[Procesar solicitud]
    Validar -->|No| Error[Devolver error]
    Procesar --> Respuesta[Enviar respuesta]
    Error --> Respuesta
    Respuesta --> Fin([Fin])
```
