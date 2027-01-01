# LAB-TAPED

**Vintage Magnetic Tape Echo · VITLABCOD Audio Pro**  
Designed by SerxDev · DSP-05 Miel · 1 de enero de 2027

**[1.0.1 UI01 · Referencia oficial congelada](docs/ui01.md)** · [Informe de Codex (PDF)](docs/pruebas/LAB-TAPED-1.0.1-UI01-Informe-publico.pdf) · [Validación en Logic Pro](docs/ui01.md#validación-en-logic-pro)

Un eco de cinta con tres cabezales. Puedes colocar un slap a 95 ms, abrir dos repeticiones a 235 y 410 ms y estirar las tres con un solo pote. También puedes dejar un cabezal a corcheas mientras los otros dos siguen tu mano. Cada uno tiene panorama, filtros, modulación y envío al lazo de realimentación.

![LAB-TAPED 1.0.1 UI01 con los tres cabezales en FREE y LOCAL, acabado Miel y placa Metal](docs/img/ui01-cabezales.jpg)

*Escena 11 «A mano». Captura de Codex en WKWebView con señal de control simulada. [Antes y después del ajuste de ventana](docs/ui01.md#comparativa-del-editor).*

## Aprobación en estudio

SerxDev probó el Audio Unit en **Logic Pro** y confirmó que el rack ocupa la ventana sin franjas negras, los tres cabezales conservan el ritmo relativo al mover TIEMPO y los barridos con realimentación alta responden como buscaba. Tras la escucha eligió LAB-TAPED como su delay de cinta habitual.

Codex comprobó que las **17 escenas** conservan el audio inicial de [RC1 AUfix](docs/rc1-aufix.md) bit a bit. UI01 mantiene los **94 parámetros** y añade al estado del plugin las tres referencias de tiempo. [Guarda una copia de los proyectos RC1 antes de actualizarlos](docs/instalacion.md#proyectos-de-rc1).

| Formato 1.0.1 UI01 | Alcance de la validación |
|---|---|
| AUv2 macOS Universal | Aprobado en Logic Pro en Apple Silicon. `auval` superado en arm64 y x86_64 mediante Rosetta. |
| VST3 macOS Universal | 12/12 combinaciones por arquitectura en el anfitrión de prueba. Pendiente de prueba en un DAW VST3. |
| VST3 Windows x64 | Compilado e inspeccionado. Pendientes carga, audio y editor en Windows. |

La referencia corresponde al uso en estudio. El código y los paquetes siguen en privado. La [matriz de validación](docs/validacion.md) detalla los avisos del AU, el alcance por plataforma y lo que queda para distribución.

## Escucha en tres pasos

1. Empieza con el monitor bajo. Carga **11 · A mano** en mono → estéreo. Mueve **TIEMPO** de 388 a 776 ms y vuelve a 388. Escucha cómo cambia la duración del patrón manteniendo su forma.
2. Prueba **03 · Cabezal fantasma**. Baja FB Send del primer cabezal y escucha el cambio en las repeticiones posteriores.
3. En **17 · La bestia**, alterna Reverse y Freeze desde Performance. **PANIC** vacía la cinta desde el frontal. El transporte y la señal seca siguen bajo el control del DAW.

## Documentación

| Documento | Contenido |
|---|---|
| [Acta de 1.0.1 UI01](docs/ui01.md) | Aprobación de SerxDev, comparativa visual, tiempos medidos e informe de Codex |
| [Instalación](docs/instalacion.md) | Identificación del kit, migración de proyectos y reversión |
| [Guía de estudio](docs/guia.md) | Seis paneles, 17 escenas, controles de directo, MIDI y modos mono |
| [Arquitectura](docs/arquitectura.md) | Recorrido de señal, tiempo maestro e integración del motor |
| [Parámetros](docs/parametros.md) | Los 94 identificadores, unidades, límites y valores iniciales |
| [Validación](docs/validacion.md) | Resultados técnicos, pruebas de estudio y antecedentes |
| [Historial](CHANGELOG.md) | Evolución del eco, RC1 AUfix y alternativa RC2 archivada |
| [Propuesta de eco compacto](docs/propuestas/eco-compacto.md) | Idea registrada para otra herramienta de cinco o seis potes |

© 2027 SerxDev · VITLABCOD Audio Pro. La documentación y las imágenes describen el producto. Las licencias de los componentes de terceros acompañan a los paquetes correspondientes.
