# libros-web

Frontend del Catálogo de Libros. Vue 3 + Vite + TypeScript + Vue Router.

| Ruta | Vista | Endpoint |
| --- | --- | --- |
| / | ListaView | GET /api/libros |
| /libros/:id | DetalleView | GET /api/libros/:id |
| /nuevo | NuevoView | POST /api/libros |

## Desarrollo (Consola 2)

Con el backend corriendo en el puerto 3000:

```bash
npm install
npm run dev        # http://localhost:5173
```

La URL de la API se lee de `VITE_API_URL` (`.env.development`).