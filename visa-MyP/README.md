# VisaMyP

> **Caso de estudio.** Este repositorio documenta el problema y la solución de un proyecto real; el código fuente no es público. El objetivo es mostrar el enfoque técnico y la capacidad de resolución, no distribuir el código.

Aplicación de escritorio (Windows Forms / .NET Framework) para automatizar la calibración de termómetros de resistencia (RTD) leyendo un multímetro de precisión Keysight/Agilent 3458A por GPIB (VISA), con conversión de ohmios a °C y generación del reporte en Excel.


## El problema

Calibrar sondas RTD contra un patrón implica leer manualmente el multímetro, anotar las resistencias, aplicar las fórmulas de conversión ohm → temperatura y vaciar todo a un reporte. Es lento, repetitivo y propenso a errores de transcripción y de cálculo.

## La solución

Una aplicación que se comunica directamente con los instrumentos por GPIB/VISA, toma las lecturas del multímetro patrón de forma automática, convierte la resistencia a temperatura mediante las fórmulas de RTD y escribe los resultados (patrón, equipo bajo calibración, variación y estado) en un libro de Excel.

## Tecnologías

`C# (.NET Framework 4.7.2)` · `Windows Forms` · `IVI VISA / NI-VISA / Keysight VISA (GPIB)` · `Microsoft.Office.Interop.Excel` · `FontAwesome.Sharp`

Puntos técnicos destacables:

- **Comunicación con instrumentos de laboratorio:** control del multímetro Keysight/Agilent 3458A por GPIB usando VISA (descubrimiento de equipos, envío de comandos y lectura de mediciones).
- **Conversión metrológica ohm → °C:** implementación de las fórmulas polinómicas de RTD (con constantes Ro, A4/B4, A8/B8) para obtener la temperatura a partir de la resistencia medida.
- **Reporte automático en Excel:** generación del libro, títulos y filas de cada medición mediante Office Interop.

## Desarrollo

Proyecto de solución sobre automatización e instrumentación. 

## Estado

En etapa funcional. La comunicación VISA, la conversión ohm → °C y la exportación a Excel están implementadas; hay módulos en refactorización.

