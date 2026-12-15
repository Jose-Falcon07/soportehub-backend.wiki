# Diagnóstico

Los siguientes escenarios sirven para diagnosticar una instalación local. Antes de cambiar archivos, compara los valores de tu equipo con los de Compose.

| Síntoma | Qué revisar |
| --- | --- |
| Docker no encuentra el archivo de construcción | Comprueba las mayúsculas del nombre y la referencia `build.dockerfile` en Compose. |
| El backend se reinicia | Revisa `docker compose logs --tail=100 soportehub`. Verifica `JWT_SECRET`, el host y las credenciales del volumen existente. Cambiar el archivo `.env` no reinicializa PostgreSQL. |
| Maven no reconoce variables | Exporta las variables en la misma terminal que ejecuta el wrapper. Si usas un IDE, configura su entorno de ejecución. |
| Aparece HTML en Postman | Desactiva temporalmente el seguimiento de redirecciones. Comprueba el login por formulario, el host y la cookie. |
| `401` o redirección al login | Revisa la vigencia del token y elimina cualquier cabecera Bearer antigua que tenga prioridad sobre la cookie. |
| `403` | Comprueba el rol, el agente asignado y, para formularios protegidos, el token CSRF. |
| `404` | Verifica el UUID, la empresa, la propiedad del caso y la ruta de detalle con `tickets/tickets`. |
| `422` | Lee `message` en la respuesta de negocio. Comprueba la transición, el motivo de resolución y los campos obligatorios. |
| `429` | Distingue entre intentos fallidos de acceso y el límite de solicitudes. Respeta `Retry-After` cuando esté presente. |
| `503` al invitar | Comprueba la conexión a Redis y vuelve a revisar el estado de la invitación. |

---

[[Home]] · Siguiente página → [[Publicacion]]
