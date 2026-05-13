# Backend Python para Tienda

Este backend está implementado con FastAPI y provee una API REST para la tienda.

## Instalación

```bash
cd backend
python -m pip install -r requirements.txt
```

## Ejecutar servidor

El backend usa SQLite por defecto (no requiere PostgreSQL). Para ejecutar:

```bash
cd backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

El backend inicializará las tablas automáticamente en el archivo `tienda.db` y colocará los datos de ejemplo.

### Configuración de base de datos (opcional)

Puedes usar PostgreSQL configurando la variable de entorno `DATABASE_URL`:

```bash
export DATABASE_URL="postgresql+psycopg2://usuario:contraseña@localhost:5432/tienda"
# En PowerShell:
# $env:DATABASE_URL = "postgresql+psycopg2://usuario:contraseña@localhost:5432/tienda"
```

## Endpoints principales

- `GET /products`
- `GET /products/{product_id}`
- `GET /cart`
- `POST /cart`
- `PATCH /cart/{product_id}`
- `DELETE /cart/{product_id}`
- `DELETE /cart`
- `GET /favorites`
- `POST /favorites`
- `DELETE /favorites/{product_id}`
- `GET /profile`
- `PUT /profile`
- `GET /addresses`
- `POST /addresses`
- `PUT /addresses/{address_id}`
- `DELETE /addresses/{address_id}`
- `GET /payments`
- `POST /payments`
- `PUT /payments/{payment_id}`
- `DELETE /payments/{payment_id}`
- `GET /orders`
- `POST /orders`
