# Logistics Monitor - Backend

API sencilla construida con **Node.js + Express** que expone información de
servicios logísticos. Los datos viven en memoria (cargados desde
`data/services.json`), por lo que no se requiere base de datos.

## Requisitos

- Node.js 18 o superior

## Instalación y ejecución local

```bash
cd backend
npm install
npm start
```

El servidor quedará disponible en:

```
http://localhost:4000
```

## Endpoints disponibles

| Método | Ruta                  | Descripción                                  |
|--------|-----------------------|-----------------------------------------------|
| GET    | `/api/health`         | Verifica que el servidor está activo          |
| GET    | `/api/services`       | Lista todos los servicios                     |
| GET    | `/api/services/:id`   | Devuelve el detalle de un servicio por id     |

### Filtros opcionales en `/api/services`

```
GET /api/services?estado=Activo
GET /api/services?cliente=Nestlé
GET /api/services?nivelAlarma=Alta
GET /api/services?search=ABC123
```

`search` busca coincidencias en **placa, conductor, origen y destino**.
Los filtros pueden combinarse entre sí, por ejemplo:

```
GET /api/services?estado=Activo&nivelAlarma=Media
```

## Estructura del proyecto

```
backend/
├── data/
│   └── services.json   # Datos simulados (24 servicios)
├── server.js            # Servidor Express y definición de endpoints
├── package.json
└── README.md
```

## Despliegue

Este backend puede desplegarse fácilmente en plataformas como **Render** o
**Railway**:

1. Sube esta carpeta a un repositorio de GitHub.
2. Crea un nuevo servicio web en Render/Railway apuntando a ese repositorio.
3. Configura:
   - Build command: `npm install`
   - Start command: `npm start`
4. Render/Railway asignarán automáticamente la variable `PORT`, que ya está
   soportada por `server.js`.

Una vez desplegado, copia la URL pública (por ejemplo
`https://logistics-monitor-api.onrender.com`) y configúrala en el frontend
como `VITE_API_URL`.
