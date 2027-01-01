# Recorrido de señal e integración

La entrada llega a dos caminos. La rama directa conserva el audio de la pista. En la otra, la válvula excita la señal que alimenta la cinta. Cada cabezal aporta una lectura al retorno audible y otra al circuito de realimentación. El nivel y FB Send se pueden ajustar por separado.

```mermaid
flowchart TD
    A["Entrada"] --> B["Previo de válvula"]
    B --> C["Chorus y phaser en PRE"]
    C --> D["Motor y grabación en cinta"]
    D --> E["Tres cabezales"]
    E --> F["FB Send"]
    F --> G["Inserto y realimentación"]
    G --> D
    E --> H["Retorno audible"]
    H --> I["Chorus y phaser en POST"]
    I --> J["Muelles"]
    J --> K["Mezcla"]
    A --> K
    K --> L["Salida"]
```

El esquema sigue la señal de audio. El detector de ducking recibe la entrada. Cada efecto de modulación ocupa una sola posición, apagado, antes de la cinta o después de las lecturas. El inserto es un circuito propio dentro del lazo. La reverberación queda fuera del lazo. El previo es el modelo de válvula de TAPED.

## Límites entre módulos

| Módulo | Responsabilidad |
|---|---|
| Cinta | Escritura, retardo, saturación, desgaste, cabezales, modulación y realimentación |
| Motor | Velocidad común de grabación y lectura, deriva, freno y arranque |
| Lectura | Azimut, ventanas inversas y empalme |
| Color y espacio | Válvula, inserto, muelles y modulación PRE/POST |
| Adaptador común | Conversión de parámetros, entrega de tempo, mezcla, rutas mono, detector y medición |
| AUv2 y VST3 | Buses, formatos de audio, estado, automatización, tiempo del anfitrión y apertura de vista |
| Editor | Frontal Miel local, entrada de gestos, estados y lectura de medidores |

El DSP es C++17. Cada instancia tiene su memoria de cinta y su estado. Los seis archivos del motor aprobado se conservan sin cambios en la entrega privada. El procesador recibe buffers de coma flotante de 32 bits no intercalados. Se prepara al activar el flujo y conserva el historial entre bloques. Los controles y los medidores cruzan el límite entre el hilo de audio y la vista. Cerrar el editor deja el audio a cargo del procesador nativo.

## Tiempo maestro proporcional

[1.0.1 UI01](ui01.md) conserva el motor DSP-05 Miel y la corrección de las conversiones de texto de [RC1 AUfix](rc1-aufix.md). El nuevo cálculo actúa sobre la copia de reproducción. El parámetro local de cada cabezal conserva el valor que editó el usuario.

| Modo | Base de retardo antes de TRIM |
|---|---|
| FREE + LOCAL | Base local × TIEMPO actual / TIEMPO en la última edición de ese cabezal, limitada a 10–3.000 ms |
| FREE + CINTA | I usa ⅓ de TIEMPO, II usa ⅔ y III usa el valor completo |
| SYNC | Duración de la división elegida según los BPM efectivos |

TRIM se aplica una vez sobre la base. Cada edición local actualiza únicamente la referencia de ese cabezal. Por ejemplo, si a 776 ms se ajusta II a 300,50 ms y se devuelve el maestro a 388 ms, las lecturas en la escena 11 son 95 / 150,25 / 410 ms. La sesión guarda las tres referencias de 32 bits junto con los 94 parámetros. [Migración de estados anteriores](instalacion.md#proyectos-de-rc1)

El editor de macOS propone una vista de 800 × 840 puntos y ajusta el tamaño en pasos de 20 × 21 puntos. Si el anfitrión impone otra proporción, se redistribuyen el chasis y el panel manteniendo la geometría de los mandos, las bobinas, los vúmetros y el logotipo.

## Integración con el anfitrión

- Se aceptan 44,1, 48, 88,2 y 96 kHz. Buses 1→1, 1→2 y 2→2. La disponibilidad de 1→2 en un insert depende del anfitrión. La suma mono es la media de L y R.
- La mezcla es lineal con suavizado de aproximadamente 5 ms. A 0 % pasa la rama seca y a 100 % queda el retorno. El bypass interno deja pasar la señal seca mientras el motor continúa procesando.
- Latencia declarada de cero muestras. Los tiempos de retardo y la espera de la lectura inversa son parte del efecto. Se anuncian 60 s de cola al DAW. Freeze y la autooscilación pueden prolongarse más. Para capturarlos conviene grabar el retorno durante el tiempo deseado.
- El tempo del anfitrión tiene prioridad si está habilitado y disponible. El rango de trabajo es 40–240 BPM. El tempo manual se conserva aparte. SYNC calcula la duración por división, sin realinear la cinta al inicio de cada compás.
- VST3 aplica puntos de automatización en los desplazamientos recibidos dentro del bloque. AUv2 aplica las actualizaciones al inicio de bloque y usa el destino de las rampas. El recorrido exacto entre puntos puede variar según el formato.
- La sesión recuerda parámetros. El audio acumulado en cinta y muelles queda fuera del estado guardado. PANIC y el disparo manual de Splice son eventos y no se vuelven a ejecutar al cargar.
- WKWebView en macOS y WebView2 en Windows leen el mismo frontal local. El puente intercambia valores de control y medición. La vista no recibe buffers de audio. Windows incluye una vista Win32 de respaldo.

## Qué cambia respecto al banco Miel

El banco aplicaba un factor de escucha de 0,5 y terminaba la exportación con una cola de 8 s y un fundido de 100 ms. En el plugin, a igualdad de entrada y mezcla, el nivel nominal puede ser **6,02 dB mayor**. Al comparar, iguala niveles y tiempos de captura antes de evaluar diferencias.

El DAW se encarga de reproducir, grabar, exportar, enrutar MIDI y automatizar. El plugin conserva el acabado Miel fijo. Los controles de transporte, el selector de acabados, Web MIDI Learn y la grabadora de la edición web se quedan en el banco.

## Identificación

| Campo | Valor |
|---|---|
| AU | `aufx Tp05 VtLC` · `com.vitlabcod.LABTAPED.au` |
| VST3 | `56355450874742CE83745669744C4305` · Fx / Delay |
| VST3 macOS | `com.vitlabcod.LABTAPED.vst3` |
| Referencia oficial | 1.0.1 UI01 · AU 65537 (`0x10001`) · cotejar con el kit UI01 |
| Versión de registro de la RC1 original | AU 65536 |
| Interfaces | [Steinberg VST3](https://github.com/steinbergmedia/vst3_pluginterfaces/commit/4f547e8e102b47de4a8b8aaf343c73b700786372), licencia MIT |
| Cargador de Windows | [Microsoft WebView2 Loader](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.3856.49) x64, 1.0.3856.49 |

[Volver a la portada](../README.md)
