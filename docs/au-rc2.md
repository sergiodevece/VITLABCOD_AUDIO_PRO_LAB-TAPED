# Audio Unit 1.0.1 RC2 · Corrección de selectores y búferes

**1 de enero de 2027 · Pendiente de repetir auval en el Mac**

La revisión se limita al adaptador AUv2 y su comprobador. El motor DSP-05, la interfaz Miel, los 94 identificadores de parámetros y las 17 escenas se conservan. Ambos VST3 siguen en 1.0.0 RC1.

## Punto de partida medido en el Mac

El informe privado de validación de la RC1 se obtuvo en un Apple M5, macOS 26.5. Se ejecutaron las pruebas en arm64 nativo y en x86_64 mediante Rosetta. Las copias del AU y del VST3 instaladas coincidían con las de la entrega. Las firmas ad hoc pasaron la comprobación estricta de codesign. La instalación necesitó una excepción local de cuarentena autorizada al efecto. Estos resultados no acreditan distribución notarizada.

| Ensayo RC1 | Resultado en cada arquitectura |
|---|---|
| auval para `aufx Tp05 VtLC` | Salida 255. Pasaron 87 de 94 parámetros |
| Comprobador AU | 12 de 12 combinaciones, 17 escenas por combinación |
| Comprobador VST3 | 12 de 12 combinaciones y 416.240 comprobaciones |
| Editores WKWebView reales | Apertura, gestos sintéticos, cierre y reapertura correctos en ambos formatos |
| Automatización y recuperación | Mezcla y Feedback correctos. Coincidieron 94 lecturas tras recuperar 92 cambios y dos disparadores en reposo |

El informe cubre anfitriones de prueba en memoria. Siguen fuera de su alcance Logic Pro, otros DAW, Intel físico, Windows, escucha y sesiones largas.

## Diagnóstico en el AU

Los siete selectores anunciaban que tenían nombres y devolvían correctamente la lista. Las consultas individuales de texto devolvían el error −10879. El validador comprobó el mínimo, el valor inicial y el máximo de cada selector y registró 21 errores. Se reprodujeron los 21 contra el adaptador original en Linux.

| ID | Control | Opciones |
|---|---|---:|
| 0 | Cinta | 3 |
| 34, 43 y 52 | División I, II y III | 21 por cabezal |
| 53 y 57 | Ruta de Chorus y Phaser | 3 por efecto |
| 87 | Cambio de tiempo | 3 |

La RC2 comparte el catálogo de 75 opciones entre la lista, la conversión a texto y la conversión inversa. Cuando el anfitrión no proporciona un valor se consulta el ajuste actual. Se conservan el orden, los rangos y los valores iniciales.

Había además 18 avisos de memoria por ejecución de auval en la RC1. La comprobación de audio del Mac dio el mismo resultado en las disposiciones ensayadas. La RC2 comparte las direcciones con el callback cuando está habilitado y las disposiciones son compatibles. Cuando hace falta una memoria de entrada independiente lo refleja en la propiedad de procesamiento. El productor de audio puede devolver sus propios punteros.

## Pruebas de RC2 realizadas en Linux

| Prueba | Resultado |
|---|---|
| Mínimo, inicial y máximo | 21/21 |
| Etiquetas y conversión inversa | 75/75 en cada sentido |
| Valor actual sin pasar un valor explícito | 7/7 |
| Búferes de audio | 240 configuraciones. Cuatro frecuencias, tres rutas, cuatro tamaños de bloque y cinco modos de memoria |
| Comparación de señal con RC1 | Muestras idénticas en el ensayo. SHA-256 de ambas salidas `8bb90a7edb75328d57ed40c89240c196f08c13a7cba82592cca34b0e9f30da05` |
| AddressSanitizer y UndefinedBehaviorSanitizer | Pasan los ensayos simulados. LeakSanitizer no se pudo ejecutar en este entorno |
| Binarios | AU y comprobador universales arm64 y x86_64, firma ad hoc inspeccionada. La recompilación del kit dio archivos idénticos |

[Resultados de regresión y estructura del paquete](pruebas/au-rc2-linux.txt)

## Instalación y aceptación pendientes

Se mantiene `com.vitlabcod.LABTAPED.au` y el código `aufx Tp05 VtLC`. La versión de registro sube a 65537 para distinguirla de la RC1. El kit privado incluye los scripts `Actualizar-AU.command` y `Validar-AU.command`. El primero respalda el AU de la RC1 y se detiene si encuentra una corrección local distinta. El segundo guarda el informe de cada arquitectura en una carpeta de registros de usuario. Ambos conservan la configuración de seguridad de macOS.

1. Verificar los hashes y codesign en el Mac. Comprobar que el AU cargado sea la compilación en evaluación.
2. Ejecutar `auval -v aufx Tp05 VtLC` y `check-au` en arm64 y x86_64 con Rosetta. Guardar la salida completa y revisar expresamente los avisos de búferes, incluso con resultado satisfactorio.
3. En una copia de una sesión anterior, abrir el AU en Logic, revisar los siete menús, probar mono y estéreo, automatizar y volver a abrir. Completar la escucha antes de aprobar la versión.

El estado de la RC2 y el de otras correcciones locales se registran por separado. [Historial](../CHANGELOG.md) · [Pruebas iniciales](validacion.md) · [Portada](../README.md)
