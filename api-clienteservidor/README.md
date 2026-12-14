# Mi API Laravel — Informes y Equipos (Metrología)

> **Caso de estudio.** Este repositorio documenta el problema y la solución de un proyecto real; el código fuente no es público. El objetivo es mostrar el enfoque técnico y la capacidad de resolución, no distribuir el código.

Servicio en **Laravel 12** que expone una **API REST autenticada por tokens (Sanctum)** para consultar informes y equipos de metrología, con un **panel web de administración** de usuarios y estaciones. Es la evolución de un prototipo previo en PHP plano hacia una arquitectura más segura.

---

## El problema

Las estaciones y aplicaciones cliente necesitan leer datos de una base de datos de producción (equipos, calibraciones, informes), pero conectarlas directamente a esa base es inseguro y frágil.

## La solución

Una capa intermedia que expone los datos en JSON, entrega un token individual por dispositivo (revocable), separa la base de control de la de producción y añade un panel web para administrar usuarios y estaciones con control de permisos. Frente al prototipo anterior (una sola API Key compartida), aquí cada cliente tiene su propio token y hay roles de administración y un endpoint de salud.

## Tecnologías

`PHP 8.2` · `Laravel 12` · `Laravel Sanctum` · `MySQL / MariaDB (dos conexiones)` · `Blade` · `Tailwind CSS 4` · `Vite` · `Composer` · `npm`

Puntos técnicos: autenticación por token con Sanctum y revocación por estación, uso de múltiples conexiones de base de datos (control y producción), control de acceso por niveles mediante un middleware propio, y un endpoint de health check que verifica ambas bases.

## Ejemplo de uso

```bash
# 1) Obtener token
curl -X POST "http://localhost:8000/api/login" \
  -H "Content-Type: application/json" \
  -d "{\"email\":\"usuario@ejemplo.com\",\"password\":\"<CONTRASENA>\",\"device_name\":\"estacion-01\"}"

# 2) Consultar informes con el token
curl "http://localhost:8000/api/informes?limit=10" \
  -H "Authorization: Bearer <TOKEN>"
```

## Desarrollo

Proyecto personal en el que diseñé la **arquitectura de seguridad**: separación entre la base de control y la de producción, autenticación por token revocable por estación (Sanctum) y control de acceso por roles mediante un middleware propio. Me apoyé en **asistencia de IA** como herramienta para acelerar la implementación, manteniendo mías las decisiones de diseño y la lógica.

## Estado

En desarrollo. La API y el panel de administración funcionan; quedan pendientes mejoras de seguridad y documentación. 