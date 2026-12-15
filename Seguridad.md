# Autenticación y aislamiento entre empresas

- `AuthService` valida que la cuenta esté activa y compara la contraseña mediante BCrypt.
- `JweTokenService` genera un JWT firmado como JWS con HS256 y luego lo cifra como JWE con `dir` y A256GCM mediante Nimbus JOSE + JWT. La vigencia configurada es de 60 minutos.
- `JwtAuthenticationFilter` valida el token y comprueba su revocación. Spring Security trabaja sin sesión HTTP de servidor. La cookie `SH_TOKEN` usa `HttpOnly` y `SameSite=Strict`.
- `TenantContext` conserva la organización del usuario durante la solicitud. Los casos de uso consultan por organización y aplican restricciones adicionales para solicitantes. El cliente no elige la empresa en el JSON de creación.
- `JwtBoundCsrfTokenRepository` usa el campo `_csrf` o la cabecera `X-CSRF-TOKEN` para formularios protegidos. La configuración excluye `/api/**`, `/login`, `/logout` e `/invitation/**`. Revisa estas exclusiones antes de publicar la API con autenticación por cookie.

---

[[Home]] · Siguiente página → [[Redis]]
