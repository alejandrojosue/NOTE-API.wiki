# API de NOTE

Esta sección contiene la documentación de la API REST del sistema NOTE, incluyendo endpoints de autenticación, facturación, empresas, sucursales, productos e inventario.

## Entorno de desarrollo

* HOST: [http://localhost:1337/api/](http://localhost:1337/api/)
* Entorno: NOTE - DEV
* Autenticación: JWT (Users & Permissions)

## Carpetas / Módulos

### Auth

Contiene endpoints de autenticación y gestión de usuarios:

* **Login de usuario**
* Registro de usuario (si aplica)

**Formato de responses**

* Login correcto:

```json
{
    "jwt": "<token>",
    "user": {
        "id": 1,
        "username": "correo@ejemplo.com",
        "email": "correo@ejemplo.com",
        "role": "ADMIN"
    }
}
```

* Usuario inválido:

```json
{
    "data": null,
    "error": {
        "status": 400,
        "name": "ValidationError",
        "message": "Invalid identifier or password",
        "details": {}
    }
}
```

* Body vacío:

```json
{
    "data": null,
    "error": {
        "status": 400,
        "name": "ValidationError",
        "message": "2 errors occurred",
        "details": {
            "errors": [
                {"path": ["identifier"], "message": "identifier is a required field", "name": "ValidationError"},
                {"path": ["password"], "message": "password is a required field", "name": "ValidationError"}
            ]
        }
    }
}
```

### Empresa

Contiene endpoints relacionados con la empresa:

* Dashboard (POST)
* Crear factura (POST)
* Sucursales por usuario (GET)
* Próximamente: Inventario, reportes, etc.

**Formato de responses**

* OK (200):

```json
{
    "status": "success",
    "data": {}
}
```

* Error (400 o 500):

```json
{
    "status": "error",
    "message": "<descripción del error>"
}
```

* Sin permisos (403):

```json
{
    "data": null,
    "error": {
        "status": 403,
        "name": "ForbiddenError",
        "message": "Forbidden",
        "details": {}
    }
}
```

### Productos (próximamente)

Endpoints para crear, actualizar y listar productos.

### Sucursales (próximamente)

Endpoints para crear, actualizar y listar sucursales.

### Notas generales

* Todos los endpoints requieren token JWT excepto Login.
* El formato de responses es consistente para facilitar integración y manejo de errores.
* Para ejemplos completos de request y response se recomienda consultar la colección de Postman: [Documentación en Postman](https://note88.postman.co/workspace/NOTE-Workspace~596ae21e-d957-4968-b392-e2fdaae8b340/collection/19283031-aaaa6d9b-6688-4331-9998-0cfec3e31309?action=share&creator=19283031&active-environment=19283031-3978cf66-71f1-4ad1-bbff-b3ee532aa0fe)
