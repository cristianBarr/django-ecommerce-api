# Django E-commerce API

[![Django](https://img.shields.io/badge/Django-5.0-green.svg)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/DRF-3.15-blue.svg)](https://www.django-rest-framework.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue.svg)](https://www.postgresql.org/)
[![JWT](https://img.shields.io/badge/JWT-Auth-orange.svg)](https://jwt.io/)

API RESTful para un e-commerce: productos, carrito, órdenes y usuarios, con
autenticación JWT y una arquitectura modular por apps de Django.

## 🏗️ Arquitectura

```mermaid
graph TD
    A[Frontend] -->|REST API| B[Django DRF]
    B -->|JWT| C[Authentication]
    B -->|PostgreSQL| D[Database]
```

## 📦 Módulos

| App | Responsabilidad |
|---|---|
| `products` | Catálogo de productos |
| `cart` | Carrito de compras |
| `orders` | Órdenes y su detalle |
| `users` | Usuarios y autenticación |
| `api` | Rutas y utilidades compartidas |
| `core` | Configuración base |
| `ecommerce` | Proyecto Django (settings y URLs) |

## 🔌 Endpoints principales

| Método | Ruta | Qué hace |
|---|---|---|
| POST | `/api/token/` | Login: obtiene access + refresh |
| POST | `/api/token/refresh/` | Renueva el access token |
| GET/POST | `/api/products/` | Lista y crea productos |
| GET/POST | `/api/orders/` | Lista y crea órdenes |
| GET | `/api/orders/<id>/` | Detalle de una orden |
| GET | `/cart/` | Carrito actual |
| POST | `/cart/add/` | Agrega un producto |

## 🚀 Cómo correr

Requisitos: **Python 3.12+** y **PostgreSQL 15**.

```bash
# 1. Clonar
git clone https://github.com/cristianBarr/django-ecommerce-api.git
cd django-ecommerce-api

# 2. Entorno virtual
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # Linux/macOS

# 3. Dependencias
pip install -r requirements.txt

# 4. Variables de entorno
copy .env.example .env        # completar SECRET_KEY y credenciales de la base

# 5. Base de datos
python manage.py migrate

# 6. Servidor
python manage.py runserver
```

Documentación interactiva (DRF): `http://127.0.0.1:8000/api/`

### Alternativa: Docker

```bash
docker compose up --build
```

Levanta PostgreSQL y la API juntas (aplica migraciones solo). La API queda en
`http://127.0.0.1:8000`. No hace falta tener PostgreSQL instalado.

## 🔐 Variables de entorno

Ver `.env.example`: `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `DB_NAME`,
`DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`.

## 🧪 Tests

```bash
python manage.py test
```

## ⚠️ Seguridad

- **No** commitear `.env` ni tokens (ver `.gitignore`).
- Generar una `SECRET_KEY` larga y única por entorno.
- En producción: `DEBUG=False` y `ALLOWED_HOSTS` con el dominio real.

## 🗺️ Roadmap

- [ ] Tests de endpoints (productos, carrito, órdenes)
- [x] Dockerfile + docker-compose
- [ ] Documentación con drf-spectacular (OpenAPI)
- [ ] Deploy de demo
