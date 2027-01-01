# LAB-TAPED

**Vintage Magnetic Tape Echo · VITLABCOD Audio Pro**  
Designed by SerxDev · DSP-05 Miel · 1.0.0 RC1 · 1 de enero de 2027

Un eco de cinta con tres cabezales que pueden seguir relojes distintos. Uno puede repetir un slap a 95 ms, otro ir a corcheas y el tercero devolver señal a la cinta aunque su nivel de salida esté a cero. Hay previo de válvula, chorus, phaser, muelles y hasta un control para envejecer la cinta. En palabras de su diseñador, **una bestia parda**.

![LAB-TAPED con los tres cabezales independientes, potenciómetros Miel y placa Metal](docs/img/heads.jpg)

*Frontal de la candidata nativa, escena 11 «A mano». Captura del editor local conectado a un anfitrión de prueba simulado. Los indicadores y el tempo de esta imagen proceden del ensayo visual.*

## Estado de la candidata

| Formato | Arquitecturas del paquete | Situación |
|---|---|---|
| AUv2 para macOS | Apple Silicon e Intel, Universal 2 | Compilado. Pendientes codesign de Apple, auval y Logic Pro |
| VST3 para macOS | Apple Silicon e Intel, Universal 2 | Compilado. Pendiente carga en DAW en ambas arquitecturas |
| VST3 para Windows | x86-64 | Compilado. Pendiente carga y prueba de WebView2 en Windows |

Se han verificado las estructuras de los tres paquetes, sus identificadores y sus recursos. La compilación se realizó desde Linux. La versión Mac lleva firma ad hoc sin notarizar y el plugin para Windows carece de firma Authenticode. Las descargas de prueba, el código, las sesiones y los audios se conservan en privado.

**Referencia sonora aprobada.** Las 17 escenas del motor integrado y del renderizador C++ de Miel coincidieron muestra a muestra en Linux a 48 kHz. La comprobación de las versiones nativas en un estudio continúa abierta.

## Escucha en tres pasos

1. Empieza con el monitor bajo. Carga **11 · A mano** en mono → estéreo. Escucha cómo se separan los tres tiempos de 95, 235 y 410 ms.
2. Prueba **03 · Cabezal fantasma**. Baja el envío FB Send del primer cabezal y escucha el cambio en las repeticiones posteriores.
3. En **17 · La bestia**, alterna Reverse y Freeze desde Performance. **PANIC** vacía la cinta desde el frontal. El transporte y la señal seca siguen bajo el control del DAW.

## Documentación

| Documento | Contenido |
|---|---|
| [Instalación](docs/instalacion.md) | Rutas por sistema, comprobaciones, incidencias y retirada |
| [Guía de estudio](docs/guia.md) | Seis paneles, 17 escenas, controles de directo, MIDI y modos mono |
| [Arquitectura](docs/arquitectura.md) | Recorrido de señal, integración del motor y cambios frente al banco de escucha |
| [Parámetros](docs/parametros.md) | Los 94 identificadores, unidades, límites y valores iniciales |
| [Validación](docs/validacion.md) | Resultados con registros de prueba y protocolo para Mac y Windows |
| [Historial](CHANGELOG.md) | Del eco de tres cabezales al primer corte nativo |
| [Propuesta de eco compacto](docs/propuestas/eco-compacto.md) | Idea registrada para otra herramienta de cinco o seis potes |

© 2027 SerxDev · VITLABCOD Audio Pro. La documentación y las imágenes describen el producto. Las licencias de los componentes de terceros acompañan a los paquetes correspondientes.
