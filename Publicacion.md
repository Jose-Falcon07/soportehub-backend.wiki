# Antes de publicar

- Mantén `.env`, claves de Resend, cookies y registros fuera del repositorio. Revisa `app.log` y `log.txt` antes de compartir el código. Si ya están versionados, añadirlos a `.gitignore` por sí solo no los retira del historial.
- Para un entorno real, separa la carga de demostración de las migraciones de producción antes de inicializar la base. Sustituye las credenciales fijas de pgAdmin y limita la exposición de los servicios de datos.
- Configura HTTPS, `COOKIE_SECURE=true`, la URL pública de invitaciones y un remitente autorizado. Evita registrar enlaces de activación en entornos compartidos.
- Unifica las rutas de autenticación, detalle y salud con sus consumidores y añade pruebas de integración para permisos, aislamiento entre empresas y ciclo de vida del ticket.

---

[[Home]] · Siguiente página → [[Home]]
