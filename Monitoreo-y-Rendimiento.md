# Monitoreo y Rendimiento

Esta sección describe las prácticas de monitoreo y control de rendimiento aplicadas al backend del proyecto **EcoAventura** durante su ejecución en entorno local.

---

## Herramientas de monitoreo

Actualmente, el proyecto se ejecuta únicamente en **entorno local (localhost)**, por lo que **no se utilizan herramientas de monitoreo avanzadas** como Prometheus o Grafana.

El monitoreo se realiza mediante:
- Logs generados por Laravel
- Consola del servidor local
- Herramientas de depuración durante el desarrollo

---

## Qué se monitorea y por qué

- **Errores del sistema**  
  Para identificar fallos en la lógica del backend.

- **Respuestas de la API**  
  Para verificar el correcto funcionamiento de los endpoints.

- **Autenticación y sesiones**  
  Para validar el acceso correcto de los usuarios.

- **Consultas a la base de datos**  
  Para detectar posibles problemas de rendimiento.

Este monitoreo permite detectar errores tempranamente y mejorar la estabilidad del sistema durante el desarrollo.

---

## Métricas críticas (manuales)

Debido al entorno local, las métricas se revisan de forma manual:

- Correcto retorno de códigos HTTP (200, 400, 401, 500)
- Tiempos de respuesta percibidos en las peticiones
- Registros de errores en los logs de Laravel
- Correcta ejecución de las consultas a la base de datos

---

## Consideraciones futuras

En futuras versiones del proyecto se evaluará:
- Implementación de herramientas de monitoreo en tiempo real
- Uso de dashboards para visualización de métricas
- Optimización de rendimiento en entornos productivos
