# API REST

### Estado de la integración

El equipo realizó pruebas funcionales en **Postman** durante el desarrollo. Todas las solicitudes evaluadas devolvieron los resultados esperados. **La integración de la API REST con el resto de la aplicación quedó pendiente.** Las pruebas directas en Postman permitieron comprobar el comportamiento de los endpoints evaluados de forma independiente.

Las rutas de esta guía corresponden a los controladores de la versión revisada. Los ejemplos permiten repetir las comprobaciones en otro equipo.

La URL base local es `http://localhost:8081`. Usa el UUID del ticket en `{id}`. Los cuerpos de las operaciones REST se envían con `Content-Type: application/json`.

> [!IMPORTANT]
> `ApiAuthController` declara `POST /api/v1/auth/login`, pero `SecurityConfig` permite acceso anónimo a `/api/auth/login`. Para probar esta versión sin modificar Java, inicia sesión mediante el formulario `POST /login` y reutiliza la cookie. Para habilitar el login JSON anónimo, alinea la ruta pública de seguridad con la del controlador.

### Probar con curl o Postman

Este ejemplo inicia sesión como solicitante, consulta sus casos, crea uno en la categoría **Flota y GPS** de V5 y cierra sesión. Usa un archivo temporal para las cookies.

```bash
base=http://localhost:8081
jar=$(mktemp)
curl -i -c "$jar" "$base/login" \
  --data-urlencode 'email=cliente@istmo.pa' \
  --data-urlencode 'password=Soporte123*'

curl -i -b "$jar" "$base/api/v1/tickets/my-tickets?status=OPEN&page=0&size=10"

curl -i -b "$jar" "$base/api/v1/tickets" \
  -H 'Content-Type: application/json' \
  -d '{
    "categoryId":"c0000000-0000-0000-0000-000000000011",
    "subject":"GPS sin señal",
    "description":"El vehículo 12 dejó de reportar su ubicación.",
    "priority":"HIGH"
  }'

curl -i -b "$jar" -X POST "$base/api/v1/auth/logout"
rm -f "$jar"
```

En Postman selecciona **Body → x-www-form-urlencoded** para `/login` y envía `email` y `password`. Verifica que se guarde `SH_TOKEN` y mantén el mismo host en todas las solicitudes. Para crear o modificar tickets cambia a **Body → raw → JSON**. Si dispones del token, también puedes usar **Authorization → Bearer Token**. La cabecera tiene prioridad sobre la cookie.

### Rutas implementadas

| Método | Ruta | Entrada o resultado |
| --- | --- | --- |
| GET | `/api/v1/health` | Estado básico público del proceso. |
| POST | `/api/v1/auth/login` | `email`, `password`. Devuelve `token` y cookie si llega al controlador. Ver advertencia anterior. |
| POST | `/api/v1/auth/logout` | Revoca el token y limpia la cookie. `204`. |
| GET | `/api/v1/tickets/queue` | Cola de la empresa para administrador y supervisor. |
| GET | `/api/v1/tickets/inbox` | Casos asignados al usuario actual. Admite agente, supervisor y administrador de empresa. |
| GET | `/api/v1/tickets/my-tickets` | Casos creados por el solicitante autenticado. |
| GET | `/api/v1/tickets/tickets/{id}` | Detalle, comentarios visibles e historial. La repetición de `tickets` proviene del mapeo actual. |
| POST | `/api/v1/tickets` | `categoryId`, `subject`, `description`, `priority`. Devuelve `201` con el campo `id`. |
| POST | `/api/v2/tickets/{id}/assign` | `agentId` y `reason`. Devuelve `204`. |
| POST | `/api/v2/tickets/{id}/comments` | `body` e `internal` (booleano). Devuelve `204`. |
| POST | `/api/v1/tickets/{id}/status` | `target` y `reason`. Devuelve `204`. |
| POST | `/api/v1/tickets/{id}/reopen` | `reason`. Devuelve `204`. |

Los tres listados aceptan `status` en mayúsculas, `page` desde cero y `size` entre 1 y 50. Por defecto devuelven la primera página con 10 elementos. La respuesta contiene `content`, `page`, `size` y `total`. Para obtener la cantidad de páginas, redondea `total / size` hacia arriba.

Ejemplos de cuerpos JSON para continuar con el caso creado, usando la cuenta adecuada en cada paso.

| Acción | Cuerpo |
| --- | --- |
| Asignar al agente de Transportes del Istmo | `{"agentId":"b0000000-0000-0000-0000-000000000013","reason":"Revisar GPS"}` |
| Iniciar trabajo | `{"target":"IN_PROGRESS"}` |
| Agregar nota interna | `{"body":"Pendiente de validación técnica","internal":true}` |
| Resolver | `{"target":"RESOLVED","reason":"Se restableció la conexión del equipo"}` |
| Reabrir | `{"reason":"La señal volvió a perderse"}` |

---

[[Home]] · Siguiente página → [[Arquitectura]]
