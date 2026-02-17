# Licencia y Referencias Tecnicas

Esta sección describe la licencia bajo la cual se distribuye el proyecto **EcoAventura**, así como las principales referencias técnicas utilizadas durante su desarrollo.

---

## Licencia del proyecto

 **Licencia**: El proyecto está bajo la licencia [MIT](https://opensource.org/licenses/MIT) la cual permite el uso, copia, modificación y distribución del software con fines académicos y de aprendizaje, siempre y cuando se mantenga el aviso de copyright y la licencia original.
- **Documentación Oficial**:
  - [Laravel Documentation](https://laravel.com/docs)
  - [Google Gemini API Reference](https://ai.google.dev/docs)
  - [Sanctum Security Guide](https://laravel.com/docs/11.x/sanctum)

Esta licencia fue seleccionada por su simplicidad y compatibilidad con proyectos de código abierto y entornos educativos.

---

## Stack Tecnológico

- **Lenguaje**: [PHP ^8.2](https://www.php.net/)
- **Framework**: [Laravel 12.0](https://laravel.com/) (Última versión estable)
- **Autenticación**: [Laravel Sanctum 4.2](https://laravel.com/docs/sanctum) (Autenticación basada en tokens para APIs).
- **Base de Datos**: 
  - Desarrollo: SQLite (Predeterminado en `.env.example`).
  - Producción: Compatible con MySQL / PostgreSQL.
- **Inteligencia Artificial**: [Google Gemini Pro / Flash](https://ai.google.dev/) (Modelo `gemini-flash-latest`).
- **Gestión de Dependencias**: [Composer](https://getcomposer.org/).

---

## Dependencias Principales (`composer.json`)

### Producción
- `laravel/framework`: Núcleo del sistema.
- `laravel/sanctum`: Manejo de sesiones y tokens API.
- `waad/laravel-profanity-filter`: Filtro de groserías para reseñas y nombres de lugares.

---

## Herramientas de desarrollo

- **Composer**: Gestor de dependencias para proyectos PHP.
- **Laravel Artisan**: Herramienta de línea de comandos para tareas de desarrollo y mantenimiento.
- **Visual Studio Code**: Editor de código fuente.
- **Postman**: Herramienta para pruebas y validación de endpoints de la API.
- **Git**: Control de versiones distribuido.
- **GitHub**: Repositorio del código fuente y documentación del proyecto.

---

## Entorno de ejecución

- **Entorno local (localhost)**
- Servidor local (XAMPP, Laragon o similar)
- Configuración mediante variables de entorno (`.env`)

---

### Desarrollo y Pruebas
- `pestphp/pest`: framework de pruebas avanzado.
- `laravel/breeze`: Kit de inicio para autenticación (usado como base).
- `fakerphp/faker`: Generación de datos falsos para pruebas.

---

## Variables de Entorno Críticas (`.env`)

Para que el sistema funcione correctamente, se deben configurar las siguientes llaves:

```env
# Configuración de la App
APP_NAME=EcoAventura
APP_KEY=base64:... # Generado con php artisan key:generate

# Base de Datos
DB_CONNECTION=sqlite # o mysql

# Inteligencia Artificial
GEMINI_API_KEY=tu_llave_de_api_aqui # Requerido para el Chatbot
```

---

## Arquitectura de Carpetas

- `app/Http/Controllers/Api/`: Controladores que manejan las peticiones REST.
- `app/Models/`: Definiciones de las tablas y sus relaciones (User, Place, PartnerRequest).
- `routes/api.php`: Definición de todas las rutas y sus middlewares de protección.
- `database/migrations/`: Estructura de la base de datos controlada por versiones.
- `database/seeders/`: Datos iniciales para pruebas.

---
