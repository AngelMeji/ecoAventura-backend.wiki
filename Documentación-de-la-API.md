#  Documentación de la API - EcoAventura


##  Configuración General

- **Base URL:** `http://localhost:8000/api`
- **Headers Requeridos:**
  - `Accept: application/json`
  - `Content-Type: application/json` (para peticiones POST/PUT sin archivos)
  - `Authorization: Bearer {TOKEN}` (para rutas protegidas)

---

##  Autenticación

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

##  Categorías

### Listar Categorías
**GET** `/categories`

---

##  Lugares (Places)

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

##  Socios (Partners)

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

##  Administrador (Admin)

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

# Sistema de Notificaciones 

El sistema permite a los usuarios solicitar convertirse en "socios" (partners) para gestionar sus propios lugares. El administrador puede aprobar o rechazar estas solicitudes. Las notificaciones se generan automáticamente cuando el estado de una solicitud cambia.

## Flujo de Trabajo

1.  **Solicitud**: Un usuario autenticado envía una solicitud.
2.  **Notificación de Admin**: El administrador recibe un conteo de solicitudes pendientes.
3.  **Procesamiento**: El administrador aprueba o rechaza la solicitud.
4.  **Notificación de Usuario**: El usuario recibe una notificación informando si fue aceptado o rechazado.
5.  **Lectura**: El usuario marca la notificación como leída para que desaparezca de su lista activa.

---

## Endpoints de Usuario

### 1. Enviar Solicitud de Socio
`POST /api/partner-requests`

Crea una nueva solicitud. Un usuario no puede tener solicitudes pendientes duplicadas.

**Payload:**
```json
{
    "place_name": "Nombre del Lugar",
    "place_address": "Dirección del Lugar"
}
```

**Reglas de Negocio:**
- Si el usuario tiene 3 solicitudes rechazadas, deberá esperar 30 días para enviar una nueva.

---

### 2. Obtener Notificaciones
`GET /api/notifications`

Retorna las notificaciones relevantes según el rol del usuario.

**Respuesta para Usuario Común:**
Lista las solicitudes procesadas (aprobadas/rechazadas) que aún no han sido leídas.
```json
{
    "type": "user",
    "notifications": [
        {
            "id": 1,
            "status": "approved", // o "rejected"
            "place_name": "Eco Hotel",
            "user_read": false,
            "updated_at": "2024-02-16T..."
        }
    ]
}
```

**Respuesta para Administrador:**
Muestra el conteo de solicitudes pendientes de revisión.
```json
{
    "type": "admin",
    "count": 5
}
```

---

### 3. Marcar como Leída
`PATCH /api/notifications/{id}/read`

Cambia el estado de una notificación a "leída".

**Respuesta:**
```json
{
    "message": "Marked as read"
}
```

---

## Endpoints de Administrador

### 1. Listar Todas las Solicitudes
`GET /api/admin/partner-requests`

**Acceso:** Solo Admin.

---

### 2. Aprobar Solicitud
`PATCH /api/admin/partner-requests/{id}/approve`

**Efectos:**
- Cambia el rol del usuario a `partner`.
- Crea un borrador (draft) del lugar en la tabla `places`.
- Marca la solicitud como `approved`.

---

### 3. Rechazar Solicitud
`PATCH /api/admin/partner-requests/{id}/reject`

**Efectos:**
- Marca la solicitud como `rejected`.
- El usuario podrá ver el motivo (status) en su endpoint de notificaciones.

---



##  Códigos de Respuesta comunes
- `200 OK`: Petición exitosa.
- `201 Created`: Recurso creado exitosamente.
- `401 Unauthorized`: Token faltante o inválido.
- `403 Forbidden`: No tienes permisos para realizar esta acción.
- `422 Unprocessable Entity`: Error de validación (campos faltantes o incorrectos).
- `404 Not Found`: El recurso no existe.


