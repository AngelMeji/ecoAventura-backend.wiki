##  Requisitos Previos

Antes de comenzar, asegúrate de tener instalado lo siguiente en tu sistema:

1.  **Git**: Para la gestión de versiones.
2.  **PHP 8.3.6 o Superior**: Con las siguientes extensiones habilitadas: `bcmath`, `ctype`, `fileinfo`, `mbstring`, `openssl`, `pdo_sqlite`, `tokenizer`, `xml`.
3.  **Composer**: El gestor de dependencias de PHP.
4.  **Node.js (LTS) & NPM**: Necesarios para el procesamiento de assets y automatización.
5.  **SQLite / MySQL**: Motor de base de datos (por defecto el proyecto usa SQLite para facilitar el desarrollo).

---

##  Dependencias del Proyecto

### Núcleo (Core)
- **Laravel 12.0+**: Framework principal.
- **Sanctum**: Sistema de autenticación ligero para tokens API.
- **Eloquent ORM**: Gestión de base de datos.

### Desarrollo y Testing
- **Breeze**: Estructura básica de autenticación.
- **Pest**: Framework de testing moderno y elegante.
- **Concurrently**: Permite ejecutar el servidor y los logs simultáneamente.
- **Sail**: Entorno Docker para Laravel (opcional).

---

##  Instalación Paso a Paso

Sigue este orden cronológico para un despliegue exitoso:

### 1. Preparación del Entorno
Clona el repositorio y entra en la carpeta:
```bash
git clone <url-del-repositorio>
cd ecoAventura-backend
```

### 2. Instalación Todo-en-Uno
Hemos optimizado un comando que realiza la instalación de dependencias de PHP y JS, crea el archivo `.env`, genera claves y prepara la base de datos:
```bash
composer setup
```

### 3. Enlace del Storage
Es **fundamental** para poder visualizar las imágenes que suban los socios:
```bash
php artisan storage:link
```

---

##  Comandos de Arranque

Ofrecemos un flujo de trabajo optimizado para desarrolladores:

###  Modo Desarrollo (Recomendado)
Inicia el servidor, procesador de colas y visor de logs con un solo comando:
```bash
composer dev
```

###  Modo Servidor Simple
Si solo necesitas la API activa:
```bash
php artisan serve
```

---

##  Conectividad con el Frontend

La API está pre-configurada para integrarse sin fricciones:

- **Base URL**: `http://localhost:8000/api`
- **CORS Soportado**: `localhost:3000` (React) y `localhost:5173` (Vite).