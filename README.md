# Mi cadena de taquerías

Mi trabajo en **Nube, pieza por pieza**: la infraestructura, la app y la documentación de la taquería de Maya y Mia, nivel por nivel. Al final del curso, es mi portafolio.

| Carpeta | Qué guarda | Desde cuándo |
|---|---|---|
| `AGENTS.md` | Las reglas para tu agente y tu punto de partida: tu agente lo lee solo al empezar cada sesión (Claude Code, por `CLAUDE.md`) | Nivel 2 |
| `docs/adr/` | Un registro de decisión (ADR) por nivel | Nivel 2 (con el ADR del Nivel 1) |
| `docs/requisitos.md` | Lo que pidió el cliente, con su estado (cubierto, parcial, pendiente) y el nivel que lo cubre | Nivel 2, actualizado en cada nivel |
| `docs/diseno-de-la-solucion.md` | El documento de diseño que entrego al cliente al final de cada mundo | Fin del Mundo 1 |
| `infra/` | El código que Archie compuso en cada nivel, exportado | Nivel 2 |
| `app/` | La app de la taquería que despliega Archie | Nivel 3 |

## La arquitectura hoy

_Actualiza este diagrama cada vez que cambie la arquitectura (tu agente lo dibuja en Mermaid)._

```mermaid
flowchart LR
  cliente[Cliente] --> pendiente[Lo que construyas en el Nivel 2]
```

## Cómo trabajo

1. Diseño y decido en el lab; mi agente arma el ADR con mis decisiones y yo agrego el porqué.
2. Mi agente despliega con Archie desde una ruta probada.
3. Cada nivel termina con un commit: su ADR, los requisitos del cliente al día y el código de Archie en `infra/`.

Mundo 1: commits directos a `main`. Mundo 2: una rama y un pull request por nivel. Mundo 3: el agente jurado revisa cada pull request antes de unirlo.
