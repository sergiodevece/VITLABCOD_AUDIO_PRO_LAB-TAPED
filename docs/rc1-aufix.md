# LAB-TAPED 1.0.0 RC1 AUfix

**Referencia anterior · 1 de enero de 2027** · [Referencia oficial 1.0.1 UI01](ui01.md)

Codex validó este AUv2 en el Mac de pruebas antes de instalar UI01. El kit histórico de macOS incluye ese AU y el VST3 de la RC1 original. La [variante AU 1.0.1 RC2](au-rc2.md) queda archivada como alternativa.

## Validación de Codex en macOS

Este documento resume el informe de cierre de Codex tras la corrección en un Apple M5 con macOS 26.5. La ejecución x86_64 se hizo mediante Rosetta en el mismo equipo. La prueba en hardware Intel sigue pendiente.

| Comprobación | Resultado comunicado |
|---|---|
| `auval -v aufx Tp05 VtLC` · arm64 nativo | PASS |
| `auval -v aufx Tp05 VtLC` · x86_64 con Rosetta | PASS |
| Parámetros validados | 94/94 |
| Conversiones de texto | 75/75 |
| Automatización y persistencia de ajustes | PASS |
| Apertura y reapertura del editor | PASS |
| `Validar.command` | PASS |

## Incidencia resuelta

La RC1 original devolvía `-10879` al solicitar el texto de siete selectores. `auval` rechazaba las consultas del mínimo, el valor inicial y el máximo. El resultado previo era 87/94 parámetros válidos y 21 errores por arquitectura.

| Selector | ID | Opciones |
|---|---|---:|
| Cinta | 0 | 3 |
| División de los cabezales I, II y III | 34, 43, 52 | 63 en total |
| Ruta de Chorus y Phaser | 53, 57 | 6 en total |
| Cambio de tiempo | 87 | 3 |

Codex modificó únicamente `au/Unit.cpp` y guardó una copia del componente original. El DSP-05 Miel, el frontal y los VST3 se mantienen intactos.

## Equivalencia de audio

La comparación se hizo entre el AU corregido y la RC1 original. Las **17 escenas coincidieron bit a bit** en ambas ejecuciones.

| Ejecución | Muestras comprobadas | Diferencia de pico | Diferencia RMS |
|---|---:|---:|---:|
| arm64 nativo | 9.792.000 | 0 | 0 |
| x86_64 mediante Rosetta | 9.792.000 | 0 | 0 |

Las cifras expresan la diferencia entre señales. El [ensayo previo en Linux frente al renderizador de Miel](pruebas/paridad-float32.txt) utilizó otra referencia y otro número de muestras.

## Seguimiento

- **Búferes.** Persisten 18 avisos de gestión de memoria. Las 24 pruebas adicionales de equivalencia por arquitectura pasaron. La incidencia queda abierta como observación técnica para una revisión posterior.
- **Estudio.** Las pruebas en Logic Pro motivaron el ajuste del editor y el control proporcional de los tiempos locales. La [aprobación en Logic Pro](ui01.md#validación-en-logic-pro) corresponde a UI01.
- **Compatibilidad y distribución.** Quedan pendientes los ensayos en Intel físico, la validación del VST3 en Windows y la distribución de macOS con Developer ID y notarización.

## Identificación de la entrega privada

| Contenido | Archivo |
|---|---|
| Kit macOS Universal de RC1 AUfix | `LAB-TAPED-1.0.0-RC1-macOS-Universal-AUfix.zip` |
| Componente AUv2 corregido | `LAB-TAPED-RC1-AUv2-corregido.zip` |
| Parche del adaptador | `LAB-TAPED-RC1-AUv2.patch` |
| Evidencias y registros de validación | `LAB-TAPED-RC1-AUv2-Evidencias.zip` |

Los hashes publicados para la [RC1 original](pruebas/paquetes.txt) preceden a la corrección del AU. Para verificar esta entrega histórica se debe usar el manifiesto del kit AUfix correspondiente.

[Instalación](instalacion.md) · [Historial](../CHANGELOG.md) · [Portada](../README.md)
