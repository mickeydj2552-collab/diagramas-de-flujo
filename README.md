# diagramas-de-flujo

Repositorio para crear y compartir diagramas de flujo en Mermaid y Draw.io.

## Estructura

- `mermaid/`: diagramas en Markdown o archivos `.mmd`.
- `drawio/`: diagramas editables con Draw.io / diagrams.net.

## Ejemplo Mermaid

```mermaid
flowchart TD
    A[Inicio] --> B{¿Es válida la entrada?}
    B -->|Sí| C[Procesar datos]
    B -->|No| D[Mostrar error]
    C --> E[Fin]
    D --> E
```