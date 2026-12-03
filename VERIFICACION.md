# Verificación — `mi-api-productos`

Fecha de la verificación: **2026-12-02**.
Entorno: Windows 11, Node.js 18+, XAMPP/MySQL disponible en `127.0.0.1:3306`.
Modo activo por defecto: **Momento 1 (JSON)**, que no requiere base de datos.

## 1. Arranque del servidor

```powershell
npm install
npm start
```

Resultado esperado y observado:

```text
🚀 Servidor en http://localhost:3000
```

El servidor responde en `http://localhost:3000/api/productos`.

## 2. Pruebas funcionales con Newman

Comando:

```powershell
npx --yes newman run postman/Mi-API-Productos.postman_collection.json
```

Resultado de la ejecución:

| Métrica | Valor |
|---|---|
| Peticiones | **14** |
| Aserciones | **22** |
| Fallos | **0** |

La colección recorre el flujo completo: listado vacío, dos altas, consulta, actualización,
borrados, `404` y los tres casos de `400` (sin `nombre`, array y `text/plain`).

## 3. Casos verificados manualmente

| Caso | Resultado |
|---|---|
| `GET /api/productos` sin datos | `200 []` |
| `POST` con `nombre` y `precio` | `201` + `id` |
| `POST` sin `nombre` | `400 nombre y precio son obligatorios` |
| `POST` con array | `400 Se esperaba un objeto con nombre y precio` |
| `POST` con `text/plain` | `400 nombre y precio son obligatorios` |
| `GET /api/productos/:id` inexistente | `404 Producto no encontrado` |
| `PUT /api/productos/:id` | `200`, conserva el `id` |
| `DELETE /api/productos/:id` | `204` sin cuerpo |
| `DELETE` repetido | `404` |

## 4. Sintaxis y calidad

- **10 archivos JavaScript** validados con `node --check`: **0 errores**.
- Consultas SQL parametrizadas en SQLite y MySQL (`?` + arreglo de valores).
- Pool de conexiones en MySQL (`connectionLimit`) en lugar de una conexión por petición.
- Manejo de errores centralizado en el controlador con códigos `400/404/500`.
- No se versionan `.env`, `node_modules` ni archivos de base de datos generados.

```powershell
Get-ChildItem -LiteralPath 'mi-api-productos' -Recurse -File -Filter '*.js' |
  Where-Object { $_.FullName -notmatch '\\node_modules\\' } |
  ForEach-Object { node --check $_.FullName }
```

## 5. Búsqueda de secretos

- `.env` no está versionado; solo se publica `.env.example` con valores de plantilla.
- No hay contraseñas, tokens ni claves privadas reales en el repositorio.
- La colección Postman usa datos de ejemplo (`Laptop HP`, `Mouse Logitech`).

## 6. Checklist de la rúbrica

| Criterio | Estado | Evidencia |
|---|---|---|
| Repositorio público | ✅ | `https://github.com/juanfelasprilla60-droid/mi-api-productos` |
| Documentación de API | ✅ | `API.md` + colección Postman de 14 peticiones |
| Commits del proceso | ✅ | Historial en `main` (implementación, corrección y documentación) |
| Creación ≥ 1 mes antes de la entrega | ✅ | Creado el `2026-11-27`; entrega `2026-12-27` o después |
