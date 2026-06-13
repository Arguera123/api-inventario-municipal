# Endpoints de Activos

Los activos representan todos los bienes institucionales registrados en el inventario municipal: vehículos, mobiliario, equipo informático, herramientas, etc.

!!! note "Base URL"
    Todos los endpoints de esta sección parten de `/api/v1/assets`. Recuerda incluir tu token JWT en cada solicitud — ver [Autenticación](auth.md).

---

## Estructura de un Activo

```json
{
  "id": "ACT-2024-00142",
  "name": "Laptop Dell Latitude 5540",
  "category": "EQUIPO_INFORMATICO",
  "status": "EN_USO",
  "location": "Departamento de Catastro",
  "assignedTo": "María López",
  "serialNumber": "DL5540-XY992",
  "purchaseDate": "2024-03-15",
  "purchaseValue": 850.00,
  "currency": "USD",
  "lastAuditDate": "2025-11-20",
  "notes": "Incluye mochila y cargador"
}
```

---

## Categorías disponibles

| Código               | Descripción              |
|----------------------|--------------------------|
| `VEHICULO`           | Vehículos y motocicletas |
| `MOBILIARIO`         | Escritorios, sillas, etc.|
| `EQUIPO_INFORMATICO` | Laptops, PC, impresoras  |
| `HERRAMIENTA`        | Equipos de campo y obras |
| `ELECTRODOMESTICO`   | Equipos de cocina/limpieza|
| `OTRO`               | Activos sin categoría    |

---

## Listar activos

`GET /api/v1/assets`

Devuelve una lista paginada de todos los activos.

### Parámetros de consulta

| Parámetro  | Tipo    | Requerido | Descripción                          |
|------------|---------|-----------|--------------------------------------|
| `page`     | integer | No        | Número de página (default: 0)        |
| `size`     | integer | No        | Elementos por página (default: 20)   |
| `category` | string  | No        | Filtrar por categoría                |
| `status`   | string  | No        | `EN_USO`, `BODEGA`, `BAJA`           |
| `search`   | string  | No        | Búsqueda por nombre o serie          |

=== "cURL"

    ```bash
    curl "http://localhost:8080/api/v1/assets?page=0&size=10&category=EQUIPO_INFORMATICO" \
      -H "Authorization: Bearer <token>"
    ```

=== "JavaScript"

    ```javascript
    const params = new URLSearchParams({
      page: 0,
      size: 10,
      category: 'EQUIPO_INFORMATICO'
    });

    const res = await fetch(`/api/v1/assets?${params}`, {
      headers: { Authorization: `Bearer ${token}` }
    });
    const data = await res.json();
    ```

### Respuesta

```json
{
  "content": [ ... ],
  "totalElements": 342,
  "totalPages": 35,
  "currentPage": 0,
  "pageSize": 10
}
```

---

## Obtener un activo

`GET /api/v1/assets/{id}`

=== "cURL"

    ```bash
    curl http://localhost:8080/api/v1/assets/ACT-2024-00142 \
      -H "Authorization: Bearer <token>"
    ```

=== "JavaScript"

    ```javascript
    const res = await fetch('/api/v1/assets/ACT-2024-00142', {
      headers: { Authorization: `Bearer ${token}` }
    });
    const asset = await res.json();
    ```

---

## Registrar un activo

`POST /api/v1/assets` · Requiere `ROLE_EDITOR` o `ROLE_ADMIN`

=== "cURL"

    ```bash
    curl -X POST http://localhost:8080/api/v1/assets \
      -H "Authorization: Bearer <token>" \
      -H "Content-Type: application/json" \
      -d '{
        "name": "Silla ergonómica",
        "category": "MOBILIARIO",
        "status": "EN_USO",
        "location": "Recepción Principal",
        "purchaseDate": "2025-01-10",
        "purchaseValue": 120.00
      }'
    ```

=== "JavaScript"

    ```javascript
    const res = await fetch('/api/v1/assets', {
      method: 'POST',
      headers: {
        Authorization: `Bearer ${token}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        name: 'Silla ergonómica',
        category: 'MOBILIARIO',
        status: 'EN_USO',
        location: 'Recepción Principal',
        purchaseDate: '2025-01-10',
        purchaseValue: 120.00
      })
    });
    const newAsset = await res.json();
    ```

### Respuesta `201 Created`

```json
{
  "id": "ACT-2025-00389",
  "name": "Silla ergonómica",
  "category": "MOBILIARIO",
  "status": "EN_USO",
  "createdAt": "2025-06-13T10:22:00Z"
}
```

---

## Dar de baja un activo

`PATCH /api/v1/assets/{id}/status` · Requiere `ROLE_ADMIN`

```bash
curl -X PATCH http://localhost:8080/api/v1/assets/ACT-2024-00142/status \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "status": "BAJA", "reason": "Equipo obsoleto, fuera de garantía" }'
```

!!! warning "Acción irreversible"
    Cambiar el estado a `BAJA` elimina el activo del inventario activo. Esta operación queda registrada en el log de auditoría y no puede deshacerse desde la API.

---

## Códigos de error comunes

| Código | Significado                                 |
|--------|---------------------------------------------|
| `400`  | Datos de entrada inválidos                  |
| `401`  | Token ausente o expirado                    |
| `403`  | Rol insuficiente para la operación          |
| `404`  | Activo no encontrado                        |
| `409`  | Conflicto (número de serie duplicado)       |
| `429`  | Límite de solicitudes excedido              |

---

Vuelve al [Inicio](index.md) o revisa la [Guía de Autenticación](auth.md) si encuentras errores `401` o `403`.
