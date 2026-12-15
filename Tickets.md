# Tickets

Cada ticket tiene un UUID, un número consecutivo por organización, solicitante, categoría, prioridad y fecha límite. La categoría debe pertenecer a la empresa activa. El asunto y la descripción son obligatorios. La base admite hasta 200 y 4000 caracteres respectivamente.

```mermaid
stateDiagram-v2
    [*] --> OPEN
    OPEN --> ASSIGNED : Asignar
    ASSIGNED --> IN_PROGRESS : Iniciar
    IN_PROGRESS --> WAITING_CUSTOMER : Pedir información
    WAITING_CUSTOMER --> IN_PROGRESS : Retomar
    IN_PROGRESS --> RESOLVED : Documentar solución
    RESOLVED --> IN_PROGRESS : Reabrir en 7 días
    RESOLVED --> CLOSED : Cerrar
```

- El administrador de empresa y el supervisor pueden asignar un agente activo. Una reasignación conserva el estado y deja constancia en el historial. No se puede reasignar un caso resuelto o cerrado.
- El supervisor o el agente asignado pueden cambiar el estado. Para resolver se exige una explicación. El historial registra autor, fecha, estado previo, destino y motivo.
- El administrador de empresa, el supervisor y el solicitante propietario pueden reabrir un caso resuelto durante los siete días siguientes a la resolución. Un ticket cerrado es definitivo.
- Supervisores, agentes y solicitantes pueden comentar. El solicitante solo accede a sus casos y sus comentarios siempre son públicos dentro del ticket. Los tickets cerrados no admiten comentarios.

### Asignación y plazos

| Estrategia | Comportamiento al crear el ticket |
| --- | --- |
| `MANUAL` | El caso queda abierto hasta que se le asigne un agente. Es la opción inicial. |
| `ROUND_ROBIN` | Rota entre los agentes ordenados usando el número del ticket y la cantidad de candidatos. |
| `LEAST_LOADED` | Elige al agente con menos tickets abiertos en la empresa. |

Si no hay candidatos, la asignación automática deja el caso sin agente. El plazo de resolución (SLA) se calcula al crear el ticket. Si se omite la prioridad, se usa `MEDIUM`.

| Prioridad | Horas configuradas por V5 | Horas si falta la política |
| --- | ---: | ---: |
| `LOW` | 72 | 72 |
| `MEDIUM` | 48 | 24 |
| `HIGH` | 16 | 8 |
| `URGENT` | 4 | 2 |

Un caso aparece vencido si ha pasado la fecha límite y sigue sin resolverse ni cerrarse. Reabrirlo conserva la fecha límite original.

---

[[Home]] · Siguiente página → [[API-REST]]
