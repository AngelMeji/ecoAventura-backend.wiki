# Arquitectura

Esta sección describe la arquitectura del backend del proyecto **EcoAventura**, detallando el estilo arquitectónico, las decisiones técnicas adoptadas y su impacto en el sistema.

---

## Estilo arquitectónico

El backend del proyecto **EcoAventura** utiliza una **arquitectura monolítica con separación cliente-servidor**.

El sistema está desarrollado en **Laravel**, donde toda la lógica de negocio, acceso a datos y exposición de servicios se gestionan dentro de una misma aplicación. El backend expone una **API REST** que es consumida por el frontend desarrollado en **React**.

Esta arquitectura fue seleccionada debido a su simplicidad, facilidad de desarrollo y mantenimiento durante la fase académica del proyecto. En futuras versiones se evaluará la migración a una arquitectura de **microservicios** para mejorar la escalabilidad y la modularidad.

---

## Backlog de arquitectura

El backlog de arquitectura define las principales tareas y decisiones técnicas implementadas en el backend:

- Implementación de arquitectura monolítica en Laravel
- Exposición de una API REST para el consumo del frontend
- Separación del frontend y backend en repositorios independientes
- Gestión de configuración mediante variables de entorno
- Implementación de autenticación y autorización
- Protección de rutas mediante middleware
- Validación de datos de entrada
- Manejo centralizado de errores
- Preparación del sistema para futuras mejoras arquitectónicas

---

## Impacto en seguridad, rendimiento y disponibilidad

### Seguridad
- Uso de autenticación de usuarios
- Protección de endpoints mediante middleware
- Validación de solicitudes entrantes
- Manejo de credenciales mediante variables de entorno

### Rendimiento
- Uso de peticiones asíncronas desde el frontend
- Respuestas en formato JSON optimizadas
- Separación clara entre lógica de negocio y presentación

### Disponibilidad
- Arquitectura monolítica que facilita el despliegue local
- Manejo de errores para evitar caídas del sistema
- Base estable para futuras mejoras de escalabilidad

---

## Evolución futura

Como mejora futura, se contempla:
- Migración parcial o total a microservicios
- Implementación de caché
- Integración de herramientas de monitoreo avanzadas
- Despliegue en entornos productivos
