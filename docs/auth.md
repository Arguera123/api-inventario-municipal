# Autenticación

La API utiliza **JSON Web Tokens (JWT)** para autenticar todas las solicitudes. Cada token tiene una vigencia de 24 horas y debe enviarse en el encabezado `Authorization`.

---

## Flujo de autenticación

```
Cliente → POST /auth/login → Servidor
Servidor → Devuelve { accessToken, refreshToken }
Cliente → Incluye accessToken en cada solicitud
Cliente → POST /auth/refresh cuando el token expire
```

---

## Roles disponibles

| Rol             | Descripción                                           |
|-----------------|-------------------------------------------------------|
| `ROLE_ADMIN`    | Acceso total: crear, editar, eliminar y reportes      |
| `ROLE_EDITOR`   | Puede registrar y editar activos, sin eliminar        |
| `ROLE_VIEWER`   | Solo lectura sobre inventario                         |
| `ROLE_AUDITOR`  | Acceso a reportes y logs de cambios                   |

---

## Obtener un token

Envía una solicitud `POST` al endpoint de login con tus credenciales:

=== "cURL"

    ```bash
    curl -X POST http://localhost:8080/api/v1/auth/login \
      -H "Content-Type: application/json" \
      -d '{
        "username": "admin@alcaldia.gob.sv",
        "password": "tu_contraseña"
      }'
    ```

=== "JavaScript (fetch)"

    ```javascript
    const response = await fetch('/api/v1/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        username: 'admin@alcaldia.gob.sv',
        password: 'tu_contraseña'
      })
    });

    const { accessToken, refreshToken } = await response.json();
    ```

=== "Python (requests)"

    ```python
    import requests

    resp = requests.post(
        'http://localhost:8080/api/v1/auth/login',
        json={
            'username': 'admin@alcaldia.gob.sv',
            'password': 'tu_contraseña'
        }
    )
    data = resp.json()
    access_token = data['accessToken']
    ```

### Respuesta exitosa

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2g...",
  "expiresIn": 86400,
  "tokenType": "Bearer"
}
```

---

## Usar el token en solicitudes

Incluye el `accessToken` en el encabezado `Authorization` de cada solicitud:

```bash
curl http://localhost:8080/api/v1/assets \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9..."
```

!!! note "Formato del encabezado"
    El prefijo `Bearer ` (con espacio) es obligatorio. Solicitudes sin este formato recibirán un error `401 Unauthorized`.

---

## Renovar el token

Cuando el `accessToken` expire, usa el `refreshToken` para obtener uno nuevo sin volver a ingresar credenciales:

```bash
curl -X POST http://localhost:8080/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{ "refreshToken": "dGhpcyBpcyBhIHJlZnJlc2g..." }'
```

!!! warning "Tokens de refresco"
    Los `refreshToken` son válidos por 7 días y **solo pueden usarse una vez**. Después de renovar, recibirás un nuevo par de tokens.

---

## Cerrar sesión

Para invalidar el token activo:

```bash
curl -X POST http://localhost:8080/api/v1/auth/logout \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiJ9..."
```

---

## Siguiente paso

Con tu token listo, explora los [Endpoints de Activos](assets.md) para comenzar a gestionar el inventario.
