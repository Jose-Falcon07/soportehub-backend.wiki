# Pruebas

### Pruebas funcionales con Postman

El equipo ejecutó las solicitudes en su entorno local y confirmó que los casos probados funcionaron correctamente. La integración completa de la API REST sigue pendiente. La lista de comprobación de esta página sirve para repetir pruebas en una instalación nueva.

### Prueba automatizada

La suite incluida contiene una prueba de carga del contexto de Spring (`contextLoads`). La construcción de la imagen usa `-DskipTests`. Para ejecutar la prueba y empaquetar, prepara las variables y servicios de la alternativa local con una base de desarrollo. Una carga de contexto puede ejecutar migraciones.

```bash
./mvnw test
./mvnw clean package
```

Lista de comprobación manual para complementar la prueba de arranque.

- [ ] El formulario de acceso redirige a la pantalla correspondiente a cada rol.
- [ ] La creación devuelve `201` y la consulta de detalle reconoce el UUID devuelto.
- [ ] Un supervisor de otra empresa recibe `404` para ese UUID.
- [ ] Un solicitante no ve las notas internas.
- [ ] Resolver sin motivo devuelve `422` y el estado permanece sin cambios.
- [ ] El historial conserva las reasignaciones y los cambios de estado.
- [ ] Después de cerrar sesión, el token anterior deja de dar acceso a las rutas protegidas.

---

[[Home]] · Siguiente página → [[Diagnostico]]
