# Validación · LAB-TAPED 1.0.0 RC1 AUfix

**Referencia oficial para las pruebas de estudio · 1 de enero de 2027**

## Resultado actual en macOS

En el Apple M5, Codex obtuvo **PASS en `auval`** con arm64 nativo y x86_64 mediante Rosetta. Pasaron los 94 parámetros, las 75 conversiones de texto, la automatización, la persistencia, la reapertura del editor y `Validar.command`. Las 17 escenas coincidieron bit a bit con RC1 en 9.792.000 muestras por arquitectura.

Persisten 18 avisos de gestión de búferes. Las 24 pruebas adicionales por arquitectura confirmaron la equivalencia del audio. Consulta el [informe de RC1 AUfix](rc1-aufix.md) para identificar el componente y la entrega privada.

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

## Cobertura por plataforma

- **Mac.** En el M5, la comprobación estricta de `codesign` aceptó las firmas ad hoc de la entrega inicial. El AU corregido pasó posteriormente `auval`. La distribución con Developer ID y notarización sigue pendiente.
- **Windows.** Se ha comprobado el binario PE32+ y el cargador firmado por Microsoft. No se ha ejecutado el VST3 x64 en Windows. El intento con Wine no llegó a cargarlo porque el entorno impidió crear el socket local del servidor.
- **Editor.** Tras los ensayos en Chromium, Codex comprobó los editores reales en WKWebView en el M5. La vista de Windows con WebView2 y la alternativa Win32 siguen pendientes de prueba en Windows.

## Protocolo de aceptación en estudio

La tabla registra exclusivamente pruebas en DAW. Los resultados de `auval` y los anfitriones de ensayo se documentan aparte.

Crea una sesión de prueba con nivel de monitor reducido. Conserva una pista seca para comparar a igual volumen. Registra por separado cada combinación de formato y arquitectura.

| Sistema | Carga | Vista | Escucha | Reapertura |
|---|---|---|---|---|
| Mac arm64 · AUv2 RC1 AUfix · Logic | Pendiente | Pendiente | Pendiente | Pendiente |
| Mac Intel físico · AUv2 RC1 AUfix · Logic | Pendiente | Pendiente | Pendiente | Pendiente |
| Mac arm64 · VST3 | Pendiente | Pendiente | Pendiente | Pendiente |
| Mac Intel físico · VST3 | Pendiente | Pendiente | Pendiente | Pendiente |
| Windows x64 · VST3 | Pendiente | Pendiente | Pendiente | Pendiente |

1. Comprueba la instalación y ejecuta el validador del paquete. En AU registra `auval -v aufx Tp05 VtLC`. En VST3 registra el resultado del anfitrión incluido y, si está disponible, del validador de Steinberg.
2. Ensaya 44,1, 48, 88,2 y 96 kHz con bloques pequeños y grandes. Comprueba 1→1, 1→2 y 2→2 donde el DAW los ofrezca. Verifica los rótulos de los vúmetros, la señal seca y el bypass.
3. Escucha la escena 11 y pasa uno de sus cabezales a SYNC. A 120 BPM, una corchea sin Trim debe marcar 250 ms. Cambia a 90 BPM y comprueba aproximadamente 333 ms. Vuelve a FREE y recupera el valor local.
4. Automatiza Mezcla y Feedback. Cierra la vista durante un gesto y ábrela de nuevo. Verifica que la pista siga sonando y el DAW haya terminado la escritura del gesto. Prueba dos instancias con valores diferentes.
5. Contrasta las escenas 12 a 17. Comprueba que Tape Stop pueda volver a arrancar, que Freeze se suelte y que PANIC vacíe el historial sin detener el DAW. Prueba los CC en VST3 donde estén disponibles.
6. Guarda y reabre la sesión. Confirma los ajustes de los tres cabezales, tempo manual y efectos. Renderiza en tiempo real y sin conexión con espacio para la cola. Comprueba que el audio nuevo conserva la programación y los disparos no se repiten al recuperar el estado.

Para cerrar la candidata, anota fecha, equipo, sistema, arquitectura efectiva, DAW y versión, formato, frecuencia, tamaño de bloque y resultado de cada prueba. Un equipo Apple Silicon bajo traducción puede aportar un ensayo adicional de x86_64. Regístralo por separado de un Intel físico.

[Instalación](instalacion.md) · [Portada](../README.md)
