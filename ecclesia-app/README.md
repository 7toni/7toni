# Ecclesia Core — Gestión de Credenciales y Expedientes Pastorales

> **Caso de estudio.** Este repositorio documenta el problema y la solución de un proyecto real; el código fuente no es público. El objetivo es mostrar el enfoque técnico y la capacidad de resolución, no distribuir el código.

Plataforma web para administrar, dar seguimiento y emitir credenciales y expedientes ministeriales de iglesias locales, construida con Laravel, Inertia.js y Vue 3.

## El problema

La gestión de expedientes pastorales (datos biográficos, historial académico, licencias ministeriales, finanzas, membresía e informes anuales) suele llevarse en hojas de cálculo y documentos dispersos. Eso dificulta mantener un historial confiable de qué pastor sirvió en qué iglesia y cuándo, y hace lento y propenso a errores emitir credenciales e informes oficiales.

## La solución

Ecclesia Core centraliza esa información en un sistema relacional que separa de forma limpia la **capa pastoral** (identidad y trayectoria del ministro) de la **capa de iglesia local** (congregación como entidad autónoma), unidas por una tabla de asignaciones con fechas y roles. Sobre esa base ofrece un perfil pastoral editable, solicitudes de credenciales, informes anuales, seguimiento de casos pastorales y exportación de expedientes a PDF.

## Tecnologías

`PHP 8.2+` · `Laravel 12` · `Inertia.js 2` · `Vue 3` · `Tailwind CSS 3` · `Reka UI` · `Vite 7` · `Laravel Breeze` · `Sanctum` · `Ziggy` · `Spatie Browsershot` + `Puppeteer` · `MySQL` (XAMPP)

Puntos técnicos destacables:

- **Modelo de datos por capas con tabla puente:** `church_pastor_assignments` resuelve la relación histórica muchos-a-muchos entre iglesias y pastores (fechas de inicio/fin, rol y estatus), preservando la itinerancia ministerial en el tiempo.
- **Formulario tipo wizard multietapa:** captura guiada del expediente pastoral (datos biográficos, educación, hijos, deudas, licencias y estatus matrimonial) con arreglos anidados reactivos manejados vía `useForm` de Inertia.
- **Generación de documentos oficiales en PDF:** exportación de credenciales e informes anuales mediante Spatie Browsershot sobre Puppeteer, sin salir del flujo de la aplicación.

## Desarrollo

Diseñé el **modelo de datos por capas** (capa pastoral vs. iglesia local, unidas por una tabla puente de asignaciones) y la **lógica de negocio** del expediente ministerial. Me apoyé en **asistencia de IA** como herramienta para la generación y refactorización de código, la documentación y el diseño de interfaz, revisando y ajustando a mano las reglas de negocio.

## Estado

**En desarrollo.** Funcional en sus módulos principales (perfil pastoral, credenciales, informes anuales y casos), con detalles de pulido, mejoras de interfaz y un dashboard pendientes de depurar.

