# 💠 Zenith Finance Engine

> **Caso de estudio.** Este repositorio documenta el problema y la solución de un proyecto real; el código fuente no es público. El objetivo es mostrar el enfoque técnico y la capacidad de resolución, no distribuir el código.

> Sistema web local para el **control financiero personal/de pareja** y la **planificación de proyectos de ahorro**.

---

### El problema
Llevar las finanzas en hojas de Excel obliga a recalcular todo a mano: cuánto efectivo queda tras cada abono, qué tarjeta conviene pagar primero y si una meta de ahorro es alcanzable. Es lento y propenso a errores.

### La solución
Una aplicación que automatiza ese modelo: registra ingresos, gastos y abonos; calcula el saldo real de cada tarjeta; proyecta el flujo de caja y sugiere un **plan de pago tipo avalancha** con escenarios de interés y un checklist semanal. Todo corre **en local**, sin nube: los datos nunca salen de tu equipo.

### Tecnologías
`PHP 8` · `JavaScript (ES6+)` · `JSON` como base de datos · `Tailwind CSS` · `Chart.js` · `Lucide Icons` · servido con `XAMPP (Apache)`

**Puntos técnicos:** API REST en PHP, escritura en disco **atómica y segura** (archivo temporal + `rename` + `flock`), y una SPA sin framework que se re-renderiza en memoria tras cada operación (sin recargar la página).

---

### Desarrollo
Proyecto personal en el que definí el **modelo financiero**, la **arquitectura** (API REST en PHP + SPA sin framework) y las reglas del asesor *Plan Avalancha*. Me apoyé en **asistencia de IA** como herramienta para acelerar el prototipado y contrastar buenas prácticas, revisando y ajustando a mano la lógica y las decisiones de diseño.

### Estado
En desarrollo activo. El registro de movimientos y el asesor de *Plan Avalancha* ya funcionan; el modelo financiero se sigue afinando contra estados de cuenta reales.
