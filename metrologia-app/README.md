# Sistema de Gestión de Laboratorio de Metrología

> **Caso de estudio.** Este repositorio documenta el problema y la solución de un proyecto real; el código fuente no es público. El objetivo es mostrar el enfoque técnico y la capacidad de resolución, no distribuir el código.

Plataforma web para la gestión integral de un laboratorio de calibración y metrología: recepción y entrega de equipos, bitácora de operaciones, certificados y trazabilidad, catálogos técnicos, reportes y administración multi-sucursal.

---

## El problema

La operación de un laboratorio de metrología maneja información interdependiente (equipos, clientes, calibraciones, certificados, vencimientos, técnicos y sucursales) que suele vivir dispersa en hojas de cálculo y procesos manuales, dificultando el seguimiento, la trazabilidad y el control de calidad.

## La solución

Una plataforma que centraliza todo el flujo operativo —recepción, proceso, autorización y entrega de equipos—, gestiona certificados y su trazabilidad, mantiene catálogos técnicos normalizados, administra empresas y plantas cliente (con import/export en Excel) y controla usuarios, roles y acreditaciones con un flujo de autorizaciones y cambio de contexto por sucursal.

## Tecnologías

`PHP 8.2` · `Laravel 12` · `Inertia.js v2` · `Vue 3 (Composition API)` · `Tailwind CSS v4` · `Ziggy` · `MySQL / MariaDB` · `Maatwebsite Excel` · `Vite`

Arquitectura de monolito moderno (SPA alimentada por el backend):

```
Vue 3 + Tailwind CSS  <-- Data JSON --> Inertia.js  <-- Paginador -->  Laravel 12 + MySQL
```

## Módulos

Bitácora y operaciones de taller · Recepción / Entrega · Certificados y trazabilidad · Control de calidad · Reportes y analítica · Administración de empresas y plantas (PlantasFlat) · Catálogos técnicos (equipos, marcas, modelos, magnitudes) · Sistema y seguridad (usuarios, roles, acreditaciones, autorizaciones) · Contexto multi-sucursal.


## Estado

En desarrollo activo. Esto es una actualización para una versión con nueva tecnología.
