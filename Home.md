# **Bienvenidos al proyecto EcoAventura**
***

#  Backend - EcoAventura

Bienvenido a la documentación oficial del Backend de EcoAventura. Este espacio es la referencia técnica para desarrolladores y colaboradores sobre la arquitectura, seguridad y despliegue del núcleo del sistema.

El backend gestiona la lógica de negocio, la integridad de los datos y la comunicación entre el frontend y servicios externos (como la IA de Gemini).

---

##  Contenido de la Documentación

### Arquitectura
Explora la estructura interna del sistema:
- **Patrón Arquitectónico**: MVC (Model-View-Controller) nativo de Laravel.
- **Organización**: Estructura modular dividida en Controladores API, Modelos Eloquent y Migraciones.
- **Flujo de Datos**: Peticiones RESTful pre-procesadas por middlewares, validadas en controladores y persistidas mediante el ORM Eloquent.
- **Integraciones**: Conexión con base de datos (SQLite/MySQL) y servicios de Google Generative AI (Gemini).

###  Arquitectura de Seguridad
Medidas implementadas para la protección de la plataforma:
- **Autenticación**: Laravel Sanctum (Tokens de API seguros).
- **Autorización**: Control de acceso basado en roles (RBAC): Admin, Partner (Socio) y User.
- **Protección**: 
  - Hash de contraseñas con Bcrypt.
  - Validación estricta de datos de entrada.
  - Mitigación de inyección SQL y XSS integrada en el framework.
  - Filtro de lenguaje ofensivo para contenido generado por usuarios.
- **Variables de Entorno**: Manejo seguro de llaves de API y credenciales mediante el archivo `.env`.

###  Casos de Uso
Descripción de los flujos principales del servidor:
- **Usuarios**: Registro, login, gestión de perfiles y seguridad de contraseñas.
- **Destinos (Places)**: Ciclo de vida completo de un lugar turístico (Draft → Pending → Approved).
- **Socios (Partners)**: Sistema automatizado de postulación y ascenso de privilegios.
- **Interacción**: Sistema de comentarios moderados y chatbot guía turístico con IA.
- **Notificaciones**: Alertas internas sobre el estado de solicitudes de socios.

###  Documentación de la API
Detalles técnicos para el consumo de endpoints:
- **Base URL**: `http://localhost:8000/api` (Desarrollo)
- **Endpoints Clave**: 
  - [Guía de API de Notificaciones](file:///c:/Users/maike/OneDrive/Desktop/ecoAventura-backend/README_API_NOTIFICACIONES.md)
  - [Guía de API del Chatbot](file:///c:/Users/maike/OneDrive/Desktop/ecoAventura-backend/README_API_CHATBOT.md)

---

##  Guía de Inicio Rápido

### Requisitos Previos
- **Runtime**: PHP ^8.2
- **Base de Datos**: SQLite (desarrollo) / MySQL o PostgreSQL (producción).
- **Herramientas**: Git, Composer, NPM (para compilación de assets).

### Instalación
1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/tu-usuario/ecoaventura-backend.git
   cd ecoaventura-backend
   ```
2. **Configurar variables de entorno**:
   ```bash
   cp .env.example .env
   # Edita .env con tu GEMINI_API_KEY y credenciales de DB
   ```
3. **Instalar dependencias**:
   ```bash
   composer install
   npm install
   ```
4. **Ejecutar migraciones y semilla**:
   ```bash
   php artisan key:generate
   php artisan migrate
   ```
5. **Iniciar servidor de desarrollo**:
   ```bash
   php artisan serve
   ```

---

##  Monitoreo y Rendimiento
- **Logs**: Registros estructurados en `storage/logs/laravel.log`.
- **Caché**: Soporte para Redis/Database para optimizar consultas frecuentes a través de Laravel Cache.
- **Optimización**: Queries eficientes mediante Eager Loading para evitar el problema de N+1.

##  Licencia y Referencias
- **Licencia**: Este proyecto está bajo la licencia **MIT**.
- **Tecnologías**: Laravel 12, Sanctum, Eloquent, Gemini AI.
- **Referencias**: [REFERENCIAS_PROYECTO.md](file:///c:/Users/maike/OneDrive/Desktop/ecoAventura-backend/REFERENCIAS_PROYECTO.md).

---

##  Objetivo de esta Wiki
1. **Onboarding**: Facilitar la integración de nuevos desarrolladores al ecosistema de EcoAventura.
2. **Estándares**: Mantener la consistencia arquitectónica y el uso de buenas prácticas de Laravel.
3. **Mantenibilidad**: Asegurar que las nuevas funcionalidades respeten el flujo de seguridad y roles.

> [!TIP]
> **¿Necesitas ayuda?** Si encuentras algún error en la documentación o tienes dudas técnicas, abre un *Issue* en el repositorio o contacta con el administrador del backend.

 *Gracias por construir el futuro sostenible con EcoAventura.*

