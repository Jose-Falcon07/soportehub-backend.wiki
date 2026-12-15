# Demo

La [migración V5](https://github.com/Jose-Falcon07/soportehub-backend/blob/main/src/main/resources/db/migration/V5__seed_demo_data.sql) carga dos empresas, nueve usuarios, cuatro categorías, ocho políticas de resolución y diez tickets. La contraseña compartida **solo para la demo local** es `Soporte123*`.

| Rol | Transportes del Istmo | Clínica Santa Ana | Pantalla inicial |
| --- | --- | --- | --- |
| `COMPANY_ADMIN` | `admin@istmo.pa` | `admin@santaana.pa` | `/queue` |
| `SUPERVISOR` | `supervisor@istmo.pa` | `supervisor@santaana.pa` | `/queue` |
| `AGENT` | `agente@istmo.pa` | `agente@santaana.pa` | `/inbox` |
| `REQUESTER` | `cliente@istmo.pa` | `cliente@santaana.pa` | `/my-tickets` |

La cuenta `superadmin@soportehub.pa` tiene el rol `SUPER_ADMIN`, carece de empresa asignada y entra en `/organizations`. Su función es registrar organizaciones e invitar al primer administrador de cada una.

### Recorrido por la interfaz

1. Entra como `cliente@istmo.pa`. En `/tickets/new`, selecciona **Flota y GPS**, describe el incidente y guarda. Anota el UUID que aparece en `/tickets/{id}`.
2. Cierra sesión y entra como `supervisor@istmo.pa`. Busca el ticket en `/queue` y asígnalo al agente. La cola muestra primero los casos sin asignar y ordena por vencimiento dentro de cada grupo.
3. Entra como `agente@istmo.pa`. Abre `/inbox`, inicia el trabajo, agrega una nota interna y publica un comentario para el cliente. Al resolver, explica la solución.
4. Vuelve a entrar como cliente. Comprueba que el comentario público sea visible y la nota interna quede oculta. Si el problema persiste, usa la opción de reapertura.
5. Entra como `supervisor@santaana.pa` e intenta consultar el mismo UUID. El resultado esperado es `404`. El número visible de un ticket puede repetirse en empresas distintas.

### Administración e invitaciones

Desde `/users`, el administrador de empresa invita a otro administrador, supervisor, agente o solicitante. Desde `/settings` administra categorías, horas de resolución y estrategia de asignación mediante los formularios `/settings/categories`, `/settings/sla` y `/settings/strategy`.

La invitación crea un usuario `INVITED` y guarda en Redis un token de un solo uso durante **48 horas**. Después de confirmar la transacción, el sistema procesa el correo. El destinatario abre `/invitation/{token}`, escribe y confirma una contraseña de al menos ocho caracteres y activa su cuenta.

Si `RESEND_API_KEY` está vacía, el contenido del correo aparece en los registros de la aplicación. Para una prueba local, abre el enlace desde una ventana privada. Trata los registros como información sensible.

---

[[Home]] · Siguiente página → [[Tickets]]
