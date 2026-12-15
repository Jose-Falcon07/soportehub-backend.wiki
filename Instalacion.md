# Instalación

### Consideraciones de configuración del entorno local

Cada integrante del equipo instaló Docker y configuró las variables de entorno en su propia máquina. Al reproducir el entorno, comprueba qué puertos tienes disponibles y desde dónde se ejecuta Spring Boot. Por ejemplo, si el backend corre en Docker, se conecta a PostgreSQL mediante `postgres:5432`. Si corre en tu terminal, utiliza `localhost:5433` con los puertos publicados por Compose.

La guía describe una configuración de desarrollo local. El despliegue en producción quedó fuera del alcance de esta versión.

Ejecuta los comandos desde la raíz del repositorio, donde están [pom.xml](https://github.com/Jose-Falcon07/soportehub-backend/blob/main/pom.xml) y [docker-compose.yml](https://github.com/Jose-Falcon07/soportehub-backend/blob/main/docker-compose.yml). Los ejemplos usan Bash en Linux, Docker con Compose v2, OpenSSL y curl. Para ejecutar todo con Docker, la imagen de compilación ya incluye Maven y Java.

> [!WARNING]
> Usa una base de datos local y desechable para la primera ejecución. Flyway está activo y la migración V5 crea cuentas con una contraseña conocida, incluida una con privilegios globales. Compose publica los puertos de desarrollo y trae credenciales fijas para pgAdmin. Mantén este entorno aislado.

### 1. Preparar las variables

El archivo `.env` está excluido de Git. Este bloque crea uno con credenciales aleatorias si todavía no existe. Si ya tienes uno, revisa sus valores antes de continuar.

```bash
if [ ! -e .env ]; then
  (
    umask 077
    set -e
    dbpass=$(openssl rand -hex 24)
    secret=$(openssl rand -hex 32)
    cat > .env <<EOF
DB_NAME=soportehub_db
DB_USER=soportehub
DB_PASSWORD=$dbpass
POSTGRES_DB=soportehub_db
POSTGRES_USER=soportehub
POSTGRES_PASSWORD=$dbpass
DB_HOST=postgres
DB_PORT=5432
REDIS_HOST=redis
REDIS_PORT=6379
PORT=8081
JWT_SECRET=$secret
APP_BASE_URL=http://localhost:8081
COOKIE_SECURE=false
RATE_LIMIT_ENABLED=true
RESEND_API_KEY=
EOF
  )
fi
```

| Variables | Uso |
| --- | --- |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | Base y credenciales que lee Spring. Deben coincidir con `POSTGRES_DB`, `POSTGRES_USER` y `POSTGRES_PASSWORD` al inicializar PostgreSQL. |
| `DB_HOST`, `DB_PORT` | [application.yaml](https://github.com/Jose-Falcon07/soportehub-backend/blob/main/src/main/resources/application.yaml) construye la URL JDBC con estos valores y `DB_NAME`. Cambiar solo `DB_URL` no modifica esa URL. |
| `REDIS_HOST`, `REDIS_PORT` | Compose fija `redis:6379` para la aplicación. Desde el equipo anfitrión se usa `localhost:6380`. |
| `PORT`, `APP_BASE_URL` | Compose fija el puerto de la aplicación en 8081. La URL base se usa en los enlaces de invitación y debe ser accesible para el destinatario. |
| `JWT_SECRET` | Se requieren al menos 32 bytes UTF-8. Mantén la misma clave entre reinicios para que los tokens emitidos sigan siendo válidos. |
| `COOKIE_SECURE`, `RATE_LIMIT_ENABLED` | Para HTTP local usa `false` en la primera. En HTTPS configura `true`. La segunda activa los límites de solicitudes de la API. |
| `RESEND_API_KEY`, `RESEND_FROM` | Configuración opcional de correo. El remitente predeterminado es `SoporteHub <onboarding@resend.dev>`. Si defines un remitente con espacios en Bash, usa comillas. |

### 2. Levantar todos los servicios

En la versión del repositorio revisada, el archivo de construcción está guardado como `dockerfile` y Compose solicita `Dockerfile`. Además, el chequeo de la imagen apunta a `/api/v1/public/health` y el controlador expone `/api/v1/health`. Si tu copia conserva estas diferencias, los dos comandos con `sed` ajustan los archivos locales antes de construir la imagen en Linux.

```bash
if [ -f dockerfile ] && [ ! -f Dockerfile ]; then
  sed -i 's/dockerfile: Dockerfile/dockerfile: dockerfile/' docker-compose.yml
fi
sed -i 's|/api/v1/public/health|/api/v1/health|g' dockerfile
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs --tail=80 -f soportehub
```

Pulsa `Ctrl+C` para salir del seguimiento de registros. Los contenedores continúan en segundo plano. Cuando termine el arranque, abre [el inicio de sesión](http://localhost:8081/login) o ejecuta lo siguiente.

```bash
curl -i http://localhost:8081/api/v1/health
docker compose exec redis redis-cli ping
docker compose exec postgres sh -c 'pg_isready -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```

La primera consulta devuelve `service`, `status` y `timestamp`. El controlador responde con `UP` de forma fija. Los otros comandos permiten comprobar Redis (`PONG`) y PostgreSQL por separado.

| Servicio | Desde el equipo | Desde la red de Compose |
| --- | --- | --- |
| Spring Boot | [localhost:8081](http://localhost:8081/login) | `soportehub:8081` |
| PostgreSQL 16 Alpine | `localhost:5433` | `postgres:5432` |
| Redis 7 Alpine | `localhost:6380` | `redis:6379` |
| pgAdmin | [localhost:5050](http://localhost:5050) | `pgadmin:80` |

Para entrar a pgAdmin, consulta `PGADMIN_DEFAULT_EMAIL` y `PGADMIN_DEFAULT_PASSWORD` en Compose. Registra un servidor con host `postgres`, puerto `5432` y las credenciales de PostgreSQL del archivo `.env`.

### Alternativa con Java en el equipo

Instala JDK 21. Puedes mantener PostgreSQL y Redis en Docker y ejecutar el backend desde la terminal. Carga únicamente un `.env` de confianza y compatible con Bash. El bloque exporta las variables y luego sustituye los destinos internos por los puertos publicados.

```bash
docker compose up -d postgres redis
docker compose stop soportehub
set -a
source ./.env
set +a
export DB_HOST=localhost DB_PORT=5433 REDIS_HOST=localhost REDIS_PORT=6380
java -version
chmod +x mvnw
./mvnw spring-boot:run
```

El [Maven Wrapper](https://github.com/Jose-Falcon07/soportehub-backend/blob/main/.mvn/wrapper/maven-wrapper.properties) intenta descargar Maven 3.10.0 en el primer uso. Si la distribución no se descarga, revisa la URL y la conectividad o usa Maven instalado con `mvn spring-boot:run`. La imagen de construcción usa Maven 3.9.6.

Para detener el proceso local pulsa `Ctrl+C`. Para retirar los contenedores y conservar los volúmenes de PostgreSQL y Redis, ejecuta `docker compose down`. Evita añadir `-v` si necesitas conservar los datos.

---

[[Home]] · Siguiente página → [[Demo]]
