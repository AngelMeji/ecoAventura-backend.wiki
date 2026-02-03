# 📄 Documentación de la API - EcoAventura

Esta documentación detalla los endpoints disponibles, los parámetros requeridos y los formatos de respuesta para interactuar con el backend de EcoAventura.

## ⚙️ Configuración General

- **Base URL:** `http://localhost:8000/api`
- **Headers Requeridos:**
  - `Accept: application/json`
  - `Content-Type: application/json` (para peticiones POST/PUT sin archivos)
  - `Authorization: Bearer {TOKEN}` (para rutas protegidas)

---

## 🔐 Autenticación

### Registro de Usuario
**POST** `/register`

**Body:**
```json
{
  "name": "Juan Perez",
  "email": "juan@example.com",
  "password": "password123",
  "password_confirmation": "password123"
}
```

### Inicio de Sesión
**POST** `/login`

**Body:**
```json
{
  "email": "juan@example.com",
  "password": "password123"
}
```
**Respuesta:** Retorna el objeto `user` y el `token` de acceso.

### Perfil del Usuario
**GET** `/me` (Protegido)
Retorna la información del usuario autenticado.

---

## 📂 Categorías

### Listar Categorías
**GET** `/categories`

---

## 🌲 Lugares (Places)

### Listar Lugares (Público)
**GET** `/places`

**Parámetros (Query):**
- `category_id`: Filtrar por categoría.
- `featured`: `true`/`false` para mostrar destacados.
- `search`: Texto para buscar en nombre o descripción.
- `per_page`: Cantidad de resultados por página (por defecto 12).

### Ver Detalle de un Lugar
**GET** `/places/{slug}`

---

## 🤝 Socios (Partners)

### Mis Lugares
**GET** `/partner/places` (Protegido - Rol Partner)

### Crear Lugar
**POST** `/partner/places` (Protegido - Rol Partner)
*Esta petición debe ser `multipart/form-data` si incluye imágenes.*

**Body:**
- `name` (string)
- `category_id` (numeric)
- `short_description` (string)
- `description` (string, opcional)
- `address` (string, opcional)
- `images[]` (file, array de imágenes)
- `primary_image_index` (int, índice de la imagen principal en el array)

---

## 🛡️ Administrador (Admin)

### Gestión de Lugares
**GET** `/admin/places` (Protegido - Rol Admin)
Permite ver todos los lugares sin importar su estado.

### Aprobar/Rechazar Lugar
**PATCH** `/admin/places/{id}/status` (Protegido - Rol Admin)

**Body:**
```json
{
  "status": "approved" // Opciones: pending, approved, rejected, needs_fix
}
```

---

## ⚠️ Códigos de Respuesta comunes
- `200 OK`: Petición exitosa.
- `201 Created`: Recurso creado exitosamente.
- `401 Unauthorized`: Token faltante o inválido.
- `403 Forbidden`: No tienes permisos para realizar esta acción.
- `422 Unprocessable Entity`: Error de validación (campos faltantes o incorrectos).
- `404 Not Found`: El recurso no existe.


