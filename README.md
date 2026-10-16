# 🗂️ API Gestión de Recursos y Usuarios

API RESTful desarrollada con **FastAPI**, **Pydantic**, **APIRouter** y **Uvicorn** para la **gestión de recursos y usuarios**. Implementa el CRUD de cada entidad, organizada en routers por módulo, y utiliza validaciones de campos, incluyendo **Regex** para el correo electrónico.

## 📌 Descripción

Proyecto de práctica de desarrollo de APIs con Python. Los endpoints se agrupan con `APIRouter` (un router por entidad) y los datos de entrada se validan con modelos Pydantic. La persistencia es **en memoria**, por lo que los datos se pierden al reiniciar el servidor.

## 🧩 Modelo de datos

**Recurso**

| Campo | Tipo | Validación |
|---|---|---|
| `item_id` | `int` | Generado automáticamente (> 0). |
| `nombre` | `str` | 3 a 50 caracteres. |
| `descripcion` | `str` (opcional) | Máximo 200 caracteres. |
| `categoria` | `str` | 6 a 30 caracteres. |
| `cantidad` | `int` | Mayor o igual a 0. |
| `precio` | `float` | Mayor o igual a 0. |

**Usuario**

| Campo | Tipo | Validación |
|---|---|---|
| `user_id` | `int` | Generado automáticamente (> 0). |
| `username` | `str` | 4 a 16 caracteres. |
| `email` | `str` | Formato válido mediante **Regex**. |
| `edad` | `int` | Entre 1 y 119. |

## 🔗 Endpoints

| Módulo | Método | Ruta | Descripción |
|---|---|---|---|
| General | `GET` | `/` | Página de bienvenida con versión y rutas principales. |
| Recursos | `POST` | `/recursos/` | Crear un recurso. |
| Recursos | `GET` | `/recursos/` | Listar todos los recursos. |
| Recursos | `GET` | `/recursos/{item_id}` | Consultar un recurso por ID. |
| Recursos | `PUT` | `/recursos/{item_id}` | Actualizar un recurso (parcial). |
| Recursos | `DELETE` | `/recursos/{item_id}` | Eliminar un recurso. |
| Usuarios | `POST` | `/usuarios/` | Crear un usuario. |
| Usuarios | `GET` | `/usuarios/` | Listar todos los usuarios. |
| Usuarios | `GET` | `/usuarios/{user_id}` | Consultar un usuario por ID. |
| Usuarios | `PUT` | `/usuarios/{user_id}` | Modificar un usuario (parcial). |
| Usuarios | `DELETE` | `/usuarios/{user_id}` | Eliminar un usuario. |

Los errores se devuelven con `HTTPException` (`404` si no existe el elemento y `422` para IDs inválidos).

## 📁 Estructura del repositorio

| Archivo | Descripción |
|---|---|
| `main.py` | Aplicación FastAPI: modelos, routers y endpoints. |
| `requirements.txt` | Dependencias del proyecto. |

## 🛠️ Tecnologías

- Python 3.8 o superior
- FastAPI
- Pydantic v2
- Uvicorn

## 🚀 Cómo ejecutarlo

1. Clona el repositorio:
```bash
   git clone https://github.com/Astra-Dev01/API_Gestion_Recursos.git
   cd API_Gestion_Recursos
```
2. Instala las dependencias:
```bash
   pip install -r requirements.txt
```
3. Inicia el servidor:
```bash
   uvicorn main:app --reload
```
4. Abre la documentación interactiva (Swagger) en `http://127.0.0.1:8000/docs`.

## 🔮 Posibles mejoras

- Mover el registro de routers (`app.include_router`) y el bloque `uvicorn.run` al final del archivo, después de definir todos los endpoints de usuarios.
- Corregir el parámetro de `GET /usuarios/{user_id}` (la función usa `item_id`, que no coincide con la ruta).
- Separar la aplicación en módulos (`models/`, `routers/`, `main.py`).
- Persistencia con base de datos (SQLite/PostgreSQL) en lugar de memoria.
- Agregar pruebas automatizadas.
- Excluir `__pycache__/` con un `.gitignore`.

## 👤 Autor

Desarrollado por [Astra-Dev01](https://github.com/Astra-Dev01).
