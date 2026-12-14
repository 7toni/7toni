# Sistema de Calibración de Bloques

> **Caso de estudio.** Este repositorio documenta el problema y la solución de un proyecto real; el código fuente no es público. El objetivo es mostrar el enfoque técnico y la capacidad de resolución, no distribuir el código.

Aplicación de escritorio (WPF / .NET 8) para calibrar juegos de bloques patrón contra un comparador electrónico Mahr Millitron, automatizando la captura de lecturas por puerto serie (RS232) y el registro de resultados.


## El problema

La calibración de bloques patrón en el laboratorio se hacía leyendo manualmente el comparador y anotando cada medición a mano. Es un proceso lento, repetitivo y propenso a errores de transcripción y de conversión de unidades (µm / µin / in).

## La solución

Una aplicación de escritorio que se conecta directamente al instrumento por RS232, captura las mediciones de forma automática (lectura única o escaneo continuo), aplica las conversiones metrológicas y organiza la calibración por juegos de bloques, normas y plantillas, guardando los resultados para su consulta posterior.

## Tecnologías

`C# (.NET 8)` · `WPF` · `MVVM (CommunityToolkit.Mvvm)` · `Material Design in XAML` · `Generic Host + DI` · `System.IO.Ports (RS232)` · `ClosedXML (Excel)` · `System.Text.Json`

Puntos técnicos destacables:

- **Comunicación RS232 con hardware real:** servicio serial asíncrono que dialoga con un comparador Mahr Millitron M1240 (comandos de cero, captura única y escaneo en tiempo real), sin congelar la interfaz.
- **Conversión metrológica:** procesamiento de la trama cruda del instrumento con conversión y redondeo entre micrómetros, micropulgadas y pulgadas.
- **Arquitectura por capas con inyección de dependencias:** dominio, infraestructura y presentación separados, cableados mediante el Generic Host de .NET.

## Estado

En desarrollo. El flujo de comunicación serial, la importación desde Excel y la gestión de juegos/normas/plantillas están implementados; el proyecto de pruebas está creado pero aún sin tests.

