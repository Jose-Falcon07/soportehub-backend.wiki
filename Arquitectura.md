# Arquitectura

El código parte de [com.soportehub.backend](https://github.com/Jose-Falcon07/soportehub-backend/tree/main/src/main/java/com/soportehub/backend). Para los tickets se aplica **CQRS**. Los comandos que modifican datos usan el modelo de dominio y JPA. Las consultas construyen vistas mediante SQL y JDBC. Ambos caminos comparten la misma base PostgreSQL.

```mermaid
flowchart TD
    W[Formularios Thymeleaf] --> S[Spring Security]
    A[Clientes REST] --> S
    S --> C[Controladores]
    C --> M[Comandos de tickets]
    C --> Q[Consultas de tickets]
    M --> D[Dominio y JPA]
    D --> P[(PostgreSQL)]
    Q --> R[(Redis)]
    Q --> J[Lecturas JDBC]
    J --> P
    M --> E[Evento tras confirmar cambios]
    E --> R
```

| Directorio | Responsabilidad |
| --- | --- |
| `interfaces/web` y `interfaces/rest` | Controladores de páginas y API. |
| `application/dto` y `application/service` | Datos de entrada y salida, autenticación, comandos, consultas, estrategias y eventos. |
| `domain` | Entidades, fábrica de tickets, transiciones, excepciones y contratos de persistencia y correo. |
| `infrastructure` | Seguridad, configuración, repositorios JPA, Redis e integración con Resend. |
| `organization`, `user`, `role`, `invitation` | Administración de empresas, usuarios, roles, configuración y activación de cuentas. |
| [templates](https://github.com/Jose-Falcon07/soportehub-backend/tree/main/src/main/resources/templates) y [static](https://github.com/Jose-Falcon07/soportehub-backend/tree/main/src/main/resources/static) | Plantillas HTML, fragmentos comunes y CSS. Los textos están en [messages.properties](https://github.com/Jose-Falcon07/soportehub-backend/blob/main/src/main/resources/messages.properties). |

Para seguir una creación de principio a fin, empieza en `TicketApiController.create`, continúa en `CreateTicketCommandHandler.handle` y revisa `TicketFactory` y `Ticket`. El repositorio guarda el caso y se publica `TicketChangedEvent`. Tras confirmar la transacción, `TicketCacheInvalidationHandler` invalida los listados de la organización.

---

[[Home]] · Siguiente página → [[Patrones]]
