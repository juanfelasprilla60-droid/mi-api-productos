# Guía para el instructor — `mi-api-productos`

**Repositorio:** https://github.com/juanfelasprilla60-droid/mi-api-productos  
**Tema:** De archivos JSON a MySQL con Node.js (tres momentos sobre la misma API).  
**Estado:** funcional; por defecto está activo el Momento 1 (JSON), sin depender de MySQL.

## Requisitos

- Node.js 18+ y npm.
- MySQL/MariaDB (XAMPP) para el Momento 3. Los momentos 1 y 2 no necesitan BD externa.

## Ejecución

```bash
npm install
npm start                           # o npm run dev con nodemon
# Solo para el Momento 3 (MySQL):
# Copy-Item .env.example .env        # ajusta DB_PORT y DB_PASSWORD a tu entorno
```

Servidor: `http://localhost:3000`. Si el puerto está ocupado:
`Stop-Process -Id (Get-NetTCPConnection -LocalPort 3000 -State Listen).OwningProcess -Force`

Para MySQL, importar `database.sql` (crea la BD `taller_node` y la tabla `productos`).
La aplicación también crea la tabla automáticamente al arrancar.

## Cambiar de momento

Solo se descomentan dos líneas (detalles y ejemplos en `README.md`):

| Momento | Persistencia | Archivos a activar |
|---|---|---|
| 1 (por defecto) | `data/productos.json` | `productoModelJson` + `src/config/jsonDb.js` |
| 2 | `data/productos.db` (SQLite) | `productoModelSqlite` + `src/config/sqliteDb.js` |
| 3 | MySQL | `productoModelMysql` + `src/config/mysqlDb.js` |

Las rutas y el controlador son idénticos en los tres casos; `start()` usa `typeof` para
llamar únicamente al inicializador importado.

## Verificación con Postman / Newman

1. Importar `postman/Mi-API-Productos.postman_collection.json`.
2. Ejecutar las 14 peticiones **en orden**: la #2 guarda `productoId`, la #14 comprueba el estado final.
3. Cada petición lleva tests de código HTTP y payload.

```bash
npx --yes newman run postman/Mi-API-Productos.postman_collection.json
```

## Seguridad

El `.env` real (con la contraseña local) **no se publica**: solo `.env.example` con marcadores
de posición. Antes de ejecutar, copia la plantilla y rellena tus propios valores.
