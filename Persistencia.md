# Persistencia

[Flyway](https://github.com/Jose-Falcon07/soportehub-backend/tree/main/src/main/resources/db/migration) aplica las migraciones pendientes al iniciar Spring. Para cambios posteriores agrega una versión nueva y conserva los scripts ya aplicados.

| Versión | Contenido |
| --- | --- |
| V1 | `organizations`, `roles`, `users`, `user_roles` y `categories`. El correo es único en toda la plataforma. |
| V2 | `tickets`, `ticket_comments` y `ticket_status_history`. La pareja organización y número es única. |
| V3 | `sla_policies` para los tiempos por empresa y prioridad. |
| V4 | Índice por empresa, agente, estado y vencimiento para consultar la bandeja. |
| V5 | Datos de demostración. Se ejecuta en una base nueva con la configuración actual, sin requerir un perfil especial. |

Para revisar las migraciones instaladas en el contenedor de desarrollo, ejecuta lo siguiente.

```bash
docker compose exec postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT version, description, success FROM flyway_schema_history ORDER BY installed_rank"'
```

---

[[Home]] · Siguiente página → [[Seguridad]]
