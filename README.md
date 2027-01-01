# LAB-TAPED

**Vintage Magnetic Tape Echo · VITLABCOD Audio Pro**  
Designed by SerxDev · DSP-05 Miel · 1 de enero de 2027

**Referencia oficial para las pruebas de estudio · [LAB-TAPED 1.0.0 RC1 AUfix](docs/rc1-aufix.md)**

Un eco de cinta con tres cabezales que pueden seguir relojes distintos. Uno puede repetir un slap a 95 ms, otro ir a corcheas y el tercero devolver señal a la cinta aunque su nivel de salida esté a cero. Hay previo de válvula, chorus, phaser, muelles y hasta un control para envejecer la cinta. En palabras de su diseñador, **una bestia parda**.

![LAB-TAPED con los tres cabezales independientes, potenciómetros Miel y placa Metal](docs/img/heads.jpg)

*Frontal de la candidata nativa, escena 11 «A mano». Captura del editor local conectado a un anfitrión de prueba simulado. Los indicadores y el tempo de esta imagen proceden del ensayo visual.*

## Estado de las pruebas

El Audio Unit corregido superó `auval` en un Apple M5, tanto en arm64 nativo como en x86_64 mediante Rosetta. Codex verificó **94/94 parámetros y 75/75 conversiones de texto**. Las 17 escenas conservan el sonido de DSP-05 Miel. La comparación con la RC1 original dio diferencia de pico y RMS cero en 9.792.000 muestras por arquitectura.

| Formato | Versión de referencia | Resultado y siguiente prueba |
|---|---|---|
| AUv2 macOS Universal 2 | **1.0.0 RC1 AUfix** | Instalado y validado en el M5. Pendientes escucha en Logic Pro e Intel físico |
| VST3 macOS Universal 2 | 1.0.0 RC1, sin cambios | Superó los ensayos locales en el M5. Pendientes DAW e Intel físico |
| VST3 Windows x64 | 1.0.0 RC1, sin cambios | Compilado. Pendientes carga, audio e interfaz en Windows |

Quedan **18 avisos de búferes** sin bloqueo. Las 24 pruebas adicionales de equivalencia de audio por arquitectura pasaron. La firma de distribución con Developer ID y la notarización siguen pendientes.

El [informe de RC1 AUfix](docs/rc1-aufix.md) identifica la entrega privada validada y el alcance de las pruebas. El código, los paquetes, las sesiones y los registros originales se conservan en privado.

## Escucha en tres pasos

1. Empieza con el monitor bajo. Carga **11 · A mano** en mono → estéreo. Escucha cómo se separan los tres tiempos de 95, 235 y 410 ms.
2. Prueba **03 · Cabezal fantasma**. Baja el envío FB Send del primer cabezal y escucha el cambio en las repeticiones posteriores.
3. En **17 · La bestia**, alterna Reverse y Freeze desde Performance. **PANIC** vacía la cinta desde el frontal. El transporte y la señal seca siguen bajo el control del DAW.

## Documentación

| Documento | Contenido |
|---|---|
| [RC1 AUfix · Referencia oficial](docs/rc1-aufix.md) | Resultados de Codex en macOS, equivalencia de audio y avisos abiertos |
| [Instalación de RC1 AUfix](docs/instalacion.md) | Rutas por sistema, comprobaciones, incidencias y retirada |
| [Guía de estudio](docs/guia.md) | Seis paneles, 17 escenas, controles de directo, MIDI y modos mono |
| [Arquitectura](docs/arquitectura.md) | Recorrido de señal, integración del motor y cambios frente al banco de escucha |
| [Parámetros](docs/parametros.md) | Los 94 identificadores, unidades, límites y valores iniciales |
| [Validación](docs/validacion.md) | Resultados con registros de prueba y protocolo para Mac y Windows |
| [Historial](CHANGELOG.md) | Evolución del eco y archivo de la alternativa RC2 |
| [Propuesta de eco compacto](docs/propuestas/eco-compacto.md) | Idea registrada para otra herramienta de cinco o seis potes |

© 2027 SerxDev · VITLABCOD Audio Pro. La documentación y las imágenes describen el producto. Las licencias de los componentes de terceros acompañan a los paquetes correspondientes.
