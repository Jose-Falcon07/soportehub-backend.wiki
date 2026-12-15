# Patrones de diseño

| Patrón | Dónde seguirlo | Decisión que concentra |
| --- | --- | --- |
| Strategy | AgentAssignmentStrategy y AssignmentStrategyResolver | Selección del agente según la política de la empresa. |
| Factory | TicketFactory | Construcción del caso con su número y vencimiento. |
| Repository | TicketRepository y JpaTicketRepository | Acceso al almacenamiento desde los comandos. |
| State mediante enum | TicketStatus.allowedNext() y Ticket.moveTo() | Transiciones válidas y registro del cambio. |
| Eventos de aplicación | TicketChangedEvent y TicketCacheInvalidationHandler | Invalidación de listas tras confirmar la transacción. |

Para estudiar el flujo, sigue una creación con MANUAL y otra con LEAST_LOADED. En ambas se valida la categoría y se calcula el plazo. La estrategia determina si el caso obtiene un responsable al crearse.

---

[[Home]] · Siguiente página → [[Persistencia]]
