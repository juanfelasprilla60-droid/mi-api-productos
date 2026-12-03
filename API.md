# Documentación de API — `mi-api-productos`

API REST de productos construida con **Node.js + Express**. El mismo contrato funciona
sobre tres mecanismos de persistencia intercambiables: **JSON**, **SQLite** y **MySQL**.

- Base URL: `http://localhost:3000`
- Prefijo de recursos: `/api/productos`
- Formato: `application/json`
- Puerto configurable con `PORT` (por defecto `3000`)

## 1. Modos de persistencia

| Momento | Modelo activo | Inicialización | Almacenamiento |
|---|---|---|---|
| 1 (por defecto) | `productoModelJson` | `inicializarDB()` de `jsonDb` | `data/productos.json` |
| 2 | `productoModelSqlite` | `require('./src/config/sqliteDb')` | `data/productos.db` |
| 3 | `productoModelMysql` | `initDB()` de `mysqlDb` | Tabla `productos` en MySQL |

El cambio se hace en dos archivos (`src/controllers/productoController.js` y `server.js`),
dejando **una sola línea descomentada** en cada uno. Los endpoints y los mensajes de
error son idénticos en los tres modos.

Variables de entorno para MySQL (`.env`, no versionado):

```env
PORT=3000
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=tu_contraseña_local
DB_NAME=taller_node
```

Plantilla disponible en `.env.example`.

## 2. Recurso `producto`

| Campo | Tipo | Obligatorio | Regla |
|---|---|---|---|
| `id` | string (JSON) / integer (SQLite, MySQL) | Generado | No editable |
| `nombre` | string | Sí | No vacío |
| `precio` | number | Sí | Se convierte con `Number()` |
| `stock` | number | No | Por defecto `0`; se convierte con `Number()` |

Ejemplo:

```json
{
  "id": "1733123456789",
  "nombre": "Laptop HP",
  "precio": 2500000,
  "stock": 10
}
```

## 3. Endpoints

### 3.1 Listar productos

```http
GET /api/productos
```

- **200**: array de productos (`[]` si no hay).
- **500**: `{ "error": "<mensaje>" }`.

```json
[
  { "id": "1733123456789", "nombre": "Laptop HP", "precio": 2500000, "stock": 10 }
]
```

### 3.2 Crear producto

```http
POST /api/productos
Content-Type: application/json

{ "nombre": "Laptop HP", "precio": 2500000, "stock": 10 }
```

- **201**: producto creado con `id`.
- **400**:
  - `{ "error": "nombre y precio son obligatorios" }` si falta `nombre` o `precio`.
  - `{ "error": "Se esperaba un objeto con nombre y precio" }` si el cuerpo es un
    array o no es un objeto.
- **500**: error inesperado.

### 3.3 Obtener un producto

```http
GET /api/productos/:id
```

- **200**: producto.
- **404**: `{ "error": "Producto no encontrado" }`.

### 3.4 Actualizar producto

```http
PUT /api/productos/:id
Content-Type: application/json

{ "nombre": "Laptop HP 15", "precio": 2600000, "stock": 8 }
```

- **200**: producto actualizado. El `id` original se conserva.
- **400**: cuerpo inválido o faltan `nombre`/`precio` (en SQLite/MySQL se valida el
  objeto completo; en JSON se mezclan los campos enviados).
- **404**: `{ "error": "Producto no encontrado" }`.
- **500**: error inesperado.

### 3.5 Eliminar producto

```http
DELETE /api/productos/:id
```

- **204**: sin cuerpo.
- **404**: `{ "error": "Producto no encontrado" }`.
- **500**: error inesperado.

## 4. Resumen de códigos

| Código | Situación |
|---|---|
| `200` | Consulta o actualización exitosa |
| `201` | Producto creado |
| `204` | Producto eliminado |
| `400` | Datos faltantes, tipo inválido o cuerpo no parseable |
| `404` | `id` inexistente |
| `500` | Error interno (disco, base de datos) |

## 5. Pruebas con Postman / Newman

Colección: `postman/Mi-API-Productos.postman_collection.json` (**14 peticiones**).

Cubre el flujo completo de la guía:

1. Listado inicial vacío (`200 []`).
2. Crear *Laptop HP* (`201`).
3. Crear *Mouse Logitech* (`201`).
4. Listar los 2 productos (`200`).
5. Obtener uno por `id` (`200`).
6. Obtener `id` inexistente (`404`).
7. Actualizar producto (`200`).
8. Actualizar `id` inexistente (`404`).
9. Eliminar producto (`204`).
10. Eliminar repetido (`404`).
11. `POST` sin `nombre` (`400`).
12. `POST` con array (`400`).
13. `POST` con `Content-Type: text/plain` (`400`).
14. Listado final (`200`).

Ejecución con el servidor arrancado:

```bash
npx --yes newman run postman/Mi-API-Productos.postman_collection.json
```

> Para POST/PUT en Postman usa **Body → raw → JSON**. La petición 13 envía
> `text/plain` a propósito para comprobar que `express.json()` no la interpreta y el
> modelo responde `400`.

## 6. Notas de implementación

- Las consultas a MySQL usan `pool.execute(query, [valores])` con parámetros (`?`),
  lo que evita inyección SQL.
- El pool reutiliza conexiones y limita la concurrencia.
- En JSON, `jsonDb.js` calcula la ruta desde su propia ubicación, por lo que funciona
  aunque `node server.js` se ejecute desde otra carpeta.
- Si `data/productos.json` está vacío o corrupto, se reinicia a `[]`.
- SQLite usa `AUTOINCREMENT` y modo WAL; los datos persisten al reiniciar.
