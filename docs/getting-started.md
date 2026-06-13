# Guía de Instalación

Esta guía te ayudará a levantar el entorno de desarrollo de la API de Inventario Municipal en tu máquina local.

## Requisitos previos

Antes de comenzar, asegúrate de tener instalado:

| Herramienta | Versión mínima | Comando de verificación    |
|-------------|----------------|----------------------------|
| Java JDK    | 17             | `java -version`            |
| Maven       | 3.8            | `mvn -version`             |
| Docker      | 24.x           | `docker --version`         |
| PostgreSQL  | 15 (opcional)  | `psql --version`           |
| Git         | 2.x            | `git --version`            |

---

## Clonar el repositorio

```bash
git clone https://github.com/Arguera/api-inventario-municipal.git
cd api-inventario-municipal
```

---

## Levantar con Docker Compose

La forma más rápida de iniciar el proyecto es usando Docker Compose, que incluye la base de datos, el backend y Nginx.

=== "Docker Compose"

    ```bash
    # Copiar variables de entorno
    cp .env.example .env

    # Levantar todos los servicios
    docker compose up -d

    # Ver logs del backend
    docker compose logs -f api
    ```

=== "Maven (local)"

    ```bash
    # Asegúrate de tener PostgreSQL corriendo localmente
    # y configura application.properties

    mvn clean install -DskipTests
    mvn spring-boot:run
    ```

=== "IntelliJ IDEA"

    1. Abre el proyecto como proyecto Maven.
    2. Configura las variables de entorno en **Run > Edit Configurations**.
    3. Ejecuta la clase `InventarioApplication.java`.

---

## Variables de entorno

Crea un archivo `.env` en la raíz del proyecto con los siguientes valores:

```env
# Base de datos
DB_HOST=localhost
DB_PORT=5432
DB_NAME=inventario_db
DB_USER=admin
DB_PASSWORD=secreto123

# JWT
JWT_SECRET=tu_clave_super_secreta_aqui
JWT_EXPIRATION_MS=86400000

# Servidor
SERVER_PORT=8080
```

!!! warning "Seguridad"
    Nunca subas el archivo `.env` a tu repositorio. Verifica que esté incluido en tu `.gitignore`.

---

## Verificar la instalación

Una vez que el servidor esté corriendo, abre tu navegador o usa `curl`:

```bash
curl http://localhost:8080/api/v1/health
```

Deberías recibir:

```json
{
  "status": "UP",
  "version": "1.2.0",
  "database": "connected"
}
```

---

## Siguiente paso

Con el entorno listo, continúa con la [Guía de Autenticación](auth.md) para obtener tu token JWT y comenzar a hacer solicitudes.
