# Redis

| Función | Duración o límite |
| --- | --- |
| Intentos fallidos por correo | 5 fallos en una ventana de 15 minutos. El acceso correcto reinicia el contador. |
| Invitaciones | 48 horas. Al consumir el token se recupera y elimina su valor. |
| Revocación al salir | El identificador `jti` permanece registrado hasta el vencimiento original del token. |
| Caché de listados | 30 segundos, con claves por organización, consulta, filtros y página. |
| Solicitudes a `/api/**` | 60 por minuto por IP sin autenticar o 300 por minuto por usuario autenticado. |
| Solicitudes GET a los tres listados | Límite adicional de 20 por minuto por usuario autenticado. |

Los contadores usan scripts Lua en Redis. El filtro informa `X-RateLimit-Limit` y `X-RateLimit-Remaining`. Cuando se supera el límite devuelve `429` con `Retry-After`. Si Redis no responde, el filtro de solicitudes registra una advertencia y deja pasar la petición. Las invitaciones pueden fallar con `503`.

---

[[Home]] · Siguiente página → [[Pruebas]]
