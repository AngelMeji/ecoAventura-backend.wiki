#  Guía de Instalación - Backend EcoAventura

Siga estos pasos para configurar y ejecutar el entorno de desarrollo del backend de EcoAventura.

---

##  Requisitos Previos

Asegúrese de tener instalado en su sistema:
- **PHP** (Versión 8.2 o superior recomendada)
- **Composer** (Gestor de dependencias de PHP)
- **SQLite** o **MySQL** (Base de datos)
- **Git**

---

##  Pasos para la Instalación

### 1. Clonar el Repositorio
Vaya a la carpeta donde desea hospedar el backend y ejecute:
```bash
git clone https://github.com/TU_USUARIO/ecoAventura-backend.git
cd ecoAventura-backend
```

### 2. Instalar Dependencias de PHP
Ejecute el comando de Composer para instalar Laravel y sus librerías:
```bash
composer install
```

### 3. Configuración del Archivo de Entorno
Cree una copia del archivo de ejemplo y configure sus credenciales:
```bash
cp .env.example .env
```
Luego, genere la clave de la aplicación:
```bash
php artisan key:generate
```

### 4. Configurar la Base de Datos
Si usa **SQL** (recomendado para desarrollo rápido y pensado para el proyecto):
1. Asegúrese de que en su `.env` tenga: `DB_CONNECTION=mysql`.
2. Cree el archivo de base de datos (si no existe):
   - En Windows: `type nul > database/database.mysql`
   - En Linux/Mac: `touch database/database.mysql`

### 5. Correr Migraciones y Seeders
Crear la base de datos:
```bash
CREATE DATABASE tu_base_de_datos;
```

Cree las tablas de la base de datos e inserte los datos iniciales (categorías, etc.):
```bash
php artisan migrate:fresh --seed
```

### 6. Configurar el API Key de Gemini (Opcional para Chatbot)
En su archivo `.env`, añada su llave de Google Gemini para que el chatbot funcione:
```env
GEMINI_API_KEY=tu_clave_aqui
```

### 7. Iniciar el Servidor
Ejecute el servidor local de desarrollo:
```bash
php artisan serve
```
El backend estará disponible en `http://localhost:8000`.

---

##  Comandos Útiles de Desarrollo

- `php artisan route:list`: Ver todos los endpoints disponibles.
- `php artisan make:controller NombreController`: Crear un nuevo controlador.
- `php artisan tinker`: Entorno interactivo para probar código PHP con la base de datos.
- `php artisan storage:link`: Crea un enlace simbólico para que las imágenes subidas sean visibles.

---

**IMPORTANTE:** Para que el backend funcione correctamente, debe tener el servidor del frontend en funcionamiento. 

>  Las instrucciones detalladas para la instalación y configuración del servidor **frontend (React)** las puedes encontrar en la **Wiki del repositorio de Frontend** o en su correspondiente archivo `README.md`.


---
*Documentación técnica del servidor de API - EcoAventura 2026*
