# Validación · LAB-TAPED 1.0.1 UI01

**Referencia oficial congelada el 1 de enero de 2027** · [Acta de aprobación](ui01.md) · [Informe de Codex en PDF](pruebas/LAB-TAPED-1.0.1-UI01-Informe-publico.pdf)

## Pruebas de Codex en macOS

Apple M5 con macOS 26.5. Las dos ejecuciones se realizaron en el mismo equipo. El Audio Unit y el VST3 instalados coinciden con el kit UI01. Tras actualizar el registro de macOS, Codex confirmó la versión 1.0.1 en ambas arquitecturas.

| Prueba | arm64 | x86_64 con Rosetta |
|---|---:|---:|
| `auval -v aufx Tp05 VtLC` y repetición desde `Validar.command` | PASS | PASS |
| AUv2 en AudioToolbox · rutas y frecuencias | 12/12 | 12/12 |
| VST3 en anfitrión de prueba · rutas y frecuencias | 12/12 | 12/12 |
| Escenas iniciales de AU y VST3 frente a RC1 AUfix | 17/17 | 17/17 |
| Parámetros del AU · identificadores y metadatos | 94/94 | 94/94 |
| Trazas de búferes del AU | 24/24 | 24/24 |
| Vista nativa, gestos y recuperación del estado | PASS | PASS |
| TIEMPO en Cinta, Digital y Mecánico | PASS | PASS |

**Cobertura.** Se cruzaron mono → mono, mono → estéreo y estéreo → estéreo con 44,1, 48, 88,2 y 96 kHz. El anfitrión VST3 efectuó 416.240 verificaciones por arquitectura y procesó 96.000 tramas automatizadas por combinación. En ese ensayo el render en tiempo real coincidió bit a bit con el render sin conexión.

**Paridad inicial.** A 48 kHz en estéreo, con bloques de 256 tramas, cada escena recibió dos segundos de señal determinista y cuatro de cola. Son **9.792.000 muestras por formato, versión y arquitectura**. Coincidieron las huellas del audio y de los 94 parámetros. En AU se compararon además los archivos directamente. Las 75 etiquetas se conservaron. La comparación cubre los ajustes iniciales de las escenas. Al mover TIEMPO en FREE + LOCAL, UI01 cambia expresamente la duración de las repeticiones.

**Control y editor.** El ensayo de automatización del maestro frente a cambios locales equivalentes dio una diferencia de pico cero en los tres modos. El AU conserva la precisión por bloque. El VST3 se comprobó con nueve puntos, dos dentro de un mismo bloque. El editor superó 216/216 casos de geometría en WKWebView. El [acta](ui01.md) recoge las capturas y las lecturas de los tres cabezales.

**Búferes de AU.** Cada ejecución de `auval` mantuvo los 18 avisos de [RC1 AUfix](rc1-aufix.md). El AU declara procesamiento sobre el mismo búfer y el validador observa direcciones distintas de entrada y salida. Las 24 trazas por arquitectura coincidieron con la referencia, con diferencia de audio cero y sin errores de render. El aviso sigue abierto. La página 5 del informe desglosa las pruebas.

## Protocolo de aceptación en estudio

SerxDev confirmó la carga, el ajuste del editor y la escucha del AU en Logic Pro. La [validación en Logic](ui01.md#validación-en-logic-pro) se registró después del informe técnico. Las columnas siguientes se refieren a sesiones en DAW. La recuperación de estado en el banco de Codex se evalúa por separado.

| Sistema con UI01 | Carga | Vista | Escucha | Reapertura de proyecto |
|---|---|---|---|---|
| Mac Apple Silicon · AUv2 · Logic Pro | Aprobada | Aprobada | Aprobada | Sin documentar |
| Mac Intel físico · AUv2 · Logic Pro | Pendiente | Pendiente | Pendiente | Pendiente |
| Mac Apple Silicon · VST3 | Pendiente | Pendiente | Pendiente | Pendiente |
| Mac Intel físico · VST3 | Pendiente | Pendiente | Pendiente | Pendiente |
| Windows x64 · VST3 | Pendiente | Pendiente | Pendiente | Pendiente |

## Compatibilidad y distribución

- **Mac.** Las firmas ad hoc de ambos plugins y ambos validadores son válidas. Pendientes Developer ID, notarización y pruebas en un Mac Intel físico.
- **Windows x64.** Codex generó el VST3 y su validador PE32+ con Zig 0.14.1. Comprobó la clase, las exportaciones, las licencias, el cargador WebView2 y la coincidencia del HTML con macOS. El puente y el cálculo de la vista alternativa se probaron en macOS. Faltan la ejecución en Windows y la prueba de sus editores. Plugin y validador carecen de firma Authenticode.
- **Proyectos.** El banco verificó la lectura de estados anteriores en ambos formatos. La reapertura, la automatización y los rebotes en Logic siguen sin documentar. [Precauciones al guardar](instalacion.md#proyectos-de-rc1)

## Cómo repetir las pruebas

Trabaja sobre una copia de la sesión a volumen reducido. Conserva una pista seca para comparar a igual volumen. Registra por separado cada combinación de formato y arquitectura.

1. Comprueba la instalación y ejecuta el validador del paquete. En AU registra `auval -v aufx Tp05 VtLC`. En VST3 registra el resultado del anfitrión incluido y, si está disponible, del validador de Steinberg.
2. Ensaya 44,1, 48, 88,2 y 96 kHz con bloques pequeños y grandes. Comprueba 1→1, 1→2 y 2→2 donde el DAW los ofrezca. Verifica los rótulos de los vúmetros, la señal seca y el bypass.
3. En la escena 11 mueve TIEMPO de 388 a 776 ms y de vuelta. Verifica 95 / 235 / 410 ms al regresar. Pasa uno de los cabezales a SYNC. A 120 BPM, una corchea sin Trim debe marcar 250 ms. Cambia a 90 BPM y comprueba aproximadamente 333 ms. Vuelve a FREE y recupera el valor local.
4. Automatiza Mezcla y Feedback. Cierra la vista durante un gesto y ábrela de nuevo. Verifica que la pista siga sonando y el DAW haya terminado la escritura del gesto. Prueba dos instancias con valores diferentes.
5. Contrasta las escenas 12 a 17. Comprueba que Tape Stop pueda volver a arrancar, que Freeze se suelte y que PANIC vacíe el historial sin detener el DAW. Prueba los CC en VST3 donde estén disponibles.
6. Guarda y reabre la sesión. Confirma los ajustes de los tres cabezales, sus referencias al mover TIEMPO, el tempo manual y los efectos. Renderiza en tiempo real y sin conexión con espacio para la cola. Comprueba que el audio nuevo conserva la programación y los disparos no se repiten al recuperar el estado.

En cada ensayo anota fecha, equipo, sistema, arquitectura efectiva, DAW y versión, formato, frecuencia, tamaño de bloque y resultado de cada prueba. Un equipo Apple Silicon bajo traducción puede aportar un ensayo adicional de x86_64. Regístralo por separado de un Intel físico.

## Historial de ensayos de la RC1 original en Linux

Los ensayos siguientes documentan la integración inicial, anterior a AUfix. Sus cifras y hashes se conservan para reproducir esa etapa. La [variante RC2](au-rc2.md) queda archivada por separado.

| Ensayo | Resultado | Alcance |
|---|---|---|
| [Miel C++ frente al motor integrado](pruebas/paridad-float32.txt) | 17/17 escenas idénticas byte a byte | Solo eco, 19.809.114 muestras de canal float32 a 48 kHz en Linux |
| [Referencia PCM24 del navegador](pruebas/paridad-pcm24.txt) | 17/17 dentro de 2 × 10⁻⁶ · peor pico −135,914 dBFS · peor RMS −148,745 dBFS | Misma fuente, factor 0,5 y fundido de la demo solo para comparar |
| [AUv2 simulado](pruebas/au-simulado.txt) | 12 combinaciones de frecuencia y ruta | ABI con simulación de CoreFoundation. Estado, escenas, buses, BPM, bypass y reset |
| [VST3 en Linux](pruebas/vst3-linux.txt) | 416.241 comprobaciones | Carga dinámica con vista simulada, estado, CC, puntos de automatización y 12 combinaciones |
| [Pedalboard 0.9.26](pruebas/pedalboard-linux.txt) | 24/24 configuraciones | Anfitrión externo Linux, 1→1 y 2→2, bloques de 64, 511 y 1.024 muestras, cuatro frecuencias |
| [Puente y cargador](pruebas/puente.txt) | 17 × 94 parámetros y 103 valores de vista | Serialización, errores de entrada y firma del cargador WebView2 |
| [Editor local en Chromium](pruebas/editor.txt) | Ambas vías de mensajes simuladas | Seis paneles, escenas, gestos, BPM, controles de directo, mono y tamaños de ventana |
| [Paquetes y hashes de la RC1 original](pruebas/paquetes.txt) | Tres paquetes inspeccionados | Arquitecturas, identificadores, puntos de entrada, dependencias, recursos y hashes de código |

Cada escena se procesó a 48 kHz con 198.621 cuadros de entrada seguidos de 384.000 de silencio. En el ensayo float32 se construyeron por separado la referencia original y el adaptador integrado. En la segunda comparación se aplicó la salida del banco web para contrastar sus WAV PCM24. Además, la entrada mono expandida a estéreo y la entrada estéreo con ambos canales idénticos coincidieron con bloques de 128 y 509 muestras, respectivamente. La paridad medida se limita a este banco y estas condiciones.

Las pruebas instrumentadas de los adaptadores en Linux pasaron AddressSanitizer y UndefinedBehaviorSanitizer. La detección de fugas quedó desactivada. No se ha certificado el uso de CPU ni la estabilidad en sesiones extensas.

[Instalación](instalacion.md) · [Portada](../README.md)
