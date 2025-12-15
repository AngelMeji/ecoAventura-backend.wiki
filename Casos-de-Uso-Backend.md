# Casos de Uso Backend

Esta sección describe los principales casos de uso gestionados por el backend del proyecto **EcoAventura**, los cuales soportan las funcionalidades ofrecidas al usuario a través del frontend.

---

## Casos de uso principales

### Autenticación de usuarios
- Registrar usuarios en el sistema
- Iniciar sesión
- Cerrar sesión
- Validar credenciales de acceso

### Gestión de usuarios
- Consultar información de usuarios
- Actualizar datos de usuario
- Eliminar usuarios

### Gestión de rutas ecoturísticas
- Crear rutas ecoturísticas
- Consultar listado de rutas
- Obtener detalle de una ruta
- Actualizar información de rutas
- Eliminar rutas

### Gestión de comentarios
- Registrar comentarios de los usuarios
- Consultar comentarios
- Eliminar comentarios

---

## Flujo del sistema (Backend)

1. El frontend envía una solicitud HTTP a la API REST.
2. El backend recibe la solicitud y la valida.
3. Se ejecuta la lógica de negocio correspondiente.
4. Se accede a la base de datos mediante Eloquent ORM.
5. El backend genera una respuesta en formato JSON.
6. La respuesta es enviada al frontend con el código HTTP correspondiente.

---

## Relación API – Base de datos

- Cada endpoint está asociado a un controlador en Laravel.
- Los controladores interactúan con modelos para acceder a la base de datos.
- Los modelos representan las entidades principales del sistema.
- Las respuestas son retornadas en formato JSON para el consumo del frontend.

---

## Alcance

- Casos de uso implementados para entorno local
- Orientado a uso académico
- Base funcional para futuras ampliaciones del sistema
