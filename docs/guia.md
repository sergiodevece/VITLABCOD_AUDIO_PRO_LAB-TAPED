# Guía de estudio · DSP-05 Miel

Empieza a volumen bajo. Con realimentación alta, la cinta puede seguir sonando aunque termine la frase. Para interrumpir una acumulación, baja Feedback y pulsa **PANIC** en el frontal. El botón vacía los retardos y los efectos, suelta Freeze y Tape Stop y deja entrar la señal siguiente. Si la pista continúa sonando, volverá a alimentar la cinta.

## 1 · Cinta

![Panel Cinta](img/tape.jpg)

Elige **Studio** para conservar definición y margen, **Vintage** para redondear las repeticiones de forma progresiva y **Forgotten** para introducir pérdidas de contacto y fluctuaciones. Compara los tres con la escena 05 y Flutter a cero.

**Tiempo** manda sobre los cabezales que estén en FREE y vinculados a Cinta. En **11 · A mano** los tres tiempos son locales. Para oír el mando general, entra en Cabezales y pulsa LOCAL en uno de ellos. El botón pasará a indicar CINTA.

Feedback va de 0 a 120 %. En la escena 02, prueba el recorrido entre el 55 y el 65 % a nivel de monitor reducido. El punto de autooscilación cambia según los envíos, los filtros, el tipo de cinta y la entrada. Saturación colorea la grabación. Wow mueve lentamente la afinación y Flutter introduce variaciones rápidas. Edad y Desgaste modifican el estado de la cinta. Apertura regula la anchura del retorno y Ducking atenúa el eco cuando entra señal.

En un envío auxiliar, pon **Mezcla al 100 %** y regula la cantidad desde la mesa. En un insert puedes usar el ajuste de la escena. El bypass interno conserva el proceso del eco. Para reiniciar el historial utiliza PANIC.

## 2 · Cabezales

![Panel de cabezales con acabado Miel](img/heads.jpg)

- **I, II y III** activan los cabezales. Nivel regula cuánto se oye. FB Send regula cuánto vuelve a grabarse. El panorama se ajusta por separado.
- **FREE + LOCAL** admite de 10 a 3.000 ms. Arrastra la corredera de ms o escribe la cifra y pulsa Intro. Con **CINTA** los tiempos base son un tercio, dos tercios y el total del tiempo general.
- **SYNC** usa la división seleccionada y los BPM efectivos. Si Tempo DAW está activo y el proyecto comunica su tempo, TAP y el campo manual quedan bloqueados. Desactiva Tempo DAW para marcar el pulso a mano.
- **TRIM** desplaza la base de −75 % a +75 % incluso en SYNC. Por ejemplo, 1/8 a 120 BPM da 250 ms. Con Trim de +20 % se obtienen 300 ms. La lectura superior muestra el destino.
- **HP y LP** acotan la banda de cada repetición. Si HP alcanza o supera LP, la banda se atenúa mucho. LFO Rate fija la velocidad y LFO Depth la excursión. La última fila añade saturación, wow y flutter propios.

Arrastra los potes en vertical. Mantén Mayús para afinar. El doble clic recupera el valor de referencia del pote. Tras reabrir una edición manual, la referencia de reinicio es «A mano» si el estado no coincide con una escena de fábrica.

| Ruta recibida | Vúmetro izquierdo | Vúmetro derecho | Panorama |
|---|---|---|---|
| Mono → mono | Entrada mono | Salida mono | PAN actual o PAN centrado antes de sumar |
| Mono → estéreo | Salida L | Salida R | Independiente por cabezal |
| Estéreo → estéreo | Salida L | Salida R | Independiente por cabezal |

0 VU corresponde a −18 dBFS RMS. En mono, PAN centrado conserva los valores de panorama para recuperarlos al volver a estéreo. La ruta la negocia el DAW.

## 3 · Chorus y phaser

![Panel Chorus y Phaser](img/fx.jpg)

Cada efecto tiene botón OFF, PRE o POST, velocidad, profundidad y mezcla. PRE modifica lo que se imprime en la cinta. POST procesa la suma del eco. Compara 08 y 09 mientras escuchas el ataque de una misma frase. La línea inferior enseña el orden activo.

## 4 · Mecánica

![Panel Mecánica](img/mechanism.jpg)

Tape Stop frena y vuelve a arrancar con tiempos independientes. El audio directo puede seguir sonando y la cinta conserva el contenido. Pausar giro solo afecta al dibujo de los carretes.

Inestabilidad mueve el motor común. Splice añade la irregularidad del empalme y Vuelta fija la periodicidad. El pulsador dispara un empalme aislado incluso con la cantidad automática a cero. Reverse invierte ventanas de las repeticiones. Inverso controla la proporción y Ventana, el tamaño del fragmento. El sonido directo conserva su dirección.

Azimut desplaza un canal respecto al otro y atenúa agudos. Escucha su efecto en mono. En los cambios de tiempo, Digital funde lecturas y Cinta y Mecánico alteran la afinación durante la transición. Inercia modifica la respuesta.

## 5 · Circuitos

![Panel Circuitos](img/circuits.jpg)

La válvula aporta color a la entrada. Los filamentos siguen la excitación. Para aislar el **Feedback Insert**, activa un solo cabezal y deja FB Send abierto. Compara el sonido de la primera repetición con el de la segunda al subir el inserto. El filtro y la saturación actúan en cada vuelta. **Spring Reverb** aplica dispersión, caída y brillo al retorno después de los efectos POST.

## 6 · Performance

![Panel Performance](img/performance.jpg)

Con el teclado en el editor, B acciona Tape Stop, R alterna Reverse, F alterna Freeze, X dispara Splice y Esc activa PANIC. El DAW puede reservar estas teclas. Si ocurre, usa los pulsadores. Desactivar extras neutraliza las ampliaciones de DSP-05 y deja los ajustes del eco básico.

El VST3 ofrece estas asignaciones en el canal MIDI 1 mediante `IMidiMapping`. En AU, o si el anfitrión reserva los CC, utiliza el sistema de asignación de controles del DAW.

| CC | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 |
|---|---|---|---|---|---|---|---|---|
| Pote | Tiempo | Feedback | Saturación | Motor | Splice | Válvula | Muelles | Mezcla |

## Las 17 escenas

| Nº | Escena | Qué escuchar |
|---:|---|---|
| 01 | Óxido | Tres tiempos libres y circuitos adicionales en neutro |
| 02 | Al borde | Crecimiento del eco al acercarse a la autooscilación |
| 03 | Cabezal fantasma | Envío al lazo desde un cabezal con Nivel a cero |
| 04 | Cinta rota | Desajustes y degradación de Forgotten |
| 05 | Tres cintas | Una misma lectura al cambiar de modelo |
| 06 | Tres bandas | Separación por panorama y banda de frecuencias |
| 07 | Deriva | Modulación independiente de los cabezales |
| 08 | Chorus antes | Chorus grabado y phaser en el retorno |
| 09 | Phaser antes | Orden inverso al de la 08 |
| 10 | Órbita rota | Dos cabezales sincronizados y uno libre |
| 11 | A mano | Referencia de arranque, 95, 235 y 410 ms |
| 12 | Motor cansado | Inestabilidad, empalme y respuesta al freno |
| 13 | Al revés | Fragmentos invertidos en el retorno |
| 14 | Muelle corto | Color de válvula y caída breve |
| 15 | Vuelta de óxido | Banda y saturación del lazo |
| 16 | Fuera de eje | Azimut y compatibilidad mono |
| 17 | La bestia | Combinación de módulos para tocar en directo |

Todas las imágenes de esta guía proceden del editor local en Chromium con datos de control simulados. [Volver a la portada](../README.md)
