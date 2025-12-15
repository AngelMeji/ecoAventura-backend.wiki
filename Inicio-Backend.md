# Inicio Backend

El backend del proyecto **EcoAventura** es el componente encargado de gestionar la lógica de negocio, la persistencia de datos y la comunicación con el frontend a través de una **API REST**.

Este backend ha sido desarrollado utilizando el framework **Laravel**, siguiendo buenas prácticas de desarrollo y una arquitectura clara que permite el mantenimiento y la escalabilidad del sistema.

El sistema se ejecuta actualmente en un **entorno local (localhost)** y está orientado a soportar las funcionalidades principales de la plataforma de ecoturismo.

---

## Rol del Backend en el sistema

El backend cumple las siguientes responsabilidades dentro del sistema EcoAventura:

- Gestionar la autenticación y autorización de usuarios
- Procesar las solicitudes enviadas desde el frontend
- Exponer endpoints REST para el consumo de datos
- Administrar la información de rutas ecoturísticas y municipios
- Gestionar comentarios y datos asociados a los usuarios
- Controlar el acceso a los recursos del sistema

---

## Tecnologías principales

El backend está construido con las siguientes tecnologías:

- **Laravel** como framework principal
- **PHP** como lenguaje de programación
- **MySQL / MariaDB** como sistema gestor de base de datos
- **API REST** para la comunicación con el frontend
- **JSON** como formato de intercambio de datos

---

## Relación con el Frontend

El backend se comunica con el frontend desarrollado en **React** mediante una **API REST**.

El flujo de comunicación es el siguiente:
1. El frontend realiza peticiones HTTP a la API.
2. El backend procesa la solicitud.
3. Se consulta o actualiza la base de datos según corresponda.
4. El backend devuelve una respuesta en formato JSON.
5. El frontend actualiza la interfaz de usuario de forma dinámica.

Esta separación permite un desarrollo independiente entre frontend y backend, manteniendo una integración clara y organizada.

---

## Alcance actual

- Ejecución en entorno local (localhost)
- Uso académico
- Arquitectura monolítica con separación cliente-servidor
- Preparado para futuras mejoras y escalabilidad

