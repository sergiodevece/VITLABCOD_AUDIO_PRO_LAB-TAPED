# Historial de LAB-TAPED

## AUv2 1.0.1 RC2 · 1 de enero de 2027

- [Informe del M5 y revisión del AU](docs/au-rc2.md). La RC1 pasó los ensayos locales de VST3. El AU falló la consulta individual de nombres de siete parámetros.
- La RC2 incorpora conversión de texto en ambos sentidos, lectura del valor actual y manejo coherente de memoria compartida. Se mantiene la sesión y la identidad del componente. El estado de validación de la RC2 queda pendiente de auval.
- Sin cambios en los VST3, DSP-05 Miel, el frontal ni las 17 escenas.

## 1.0.0 RC1 · 1 de enero de 2027

- Integración de DSP-05 Miel en Audio Unit para macOS universal y VST3 para macOS universal y Windows x64.
- El DAW entrega audio, tempo y disposición de canales. Los tres formatos comparten 94 parámetros y las 17 escenas del frontal.
- Señal seca a ganancia unitaria. El anfitrión gobierna la duración del render. La animación de la cinta se puede pausar por separado.
- Verificación de paridad en Linux, pruebas de anfitrión e inspección de los tres paquetes. La candidata queda abierta hasta la validación en los sistemas de destino.

## Banco de escucha · Referencia Miel

| Etapa | Decisión de diseño |
|---|---|
| Primer prototipo | Independizar el eco de cinta y conservar un motor reutilizable |
| DSP-02 | Reforzar las diferencias entre Studio, Vintage y Forgotten, intensificar saturación y realimentación y separar tiempos |
| DSP-03 | Ampliar la edición de cada cabezal y añadir chorus y phaser con posición independiente |
| DSP-04 | Ajustar cada tiempo libre en milisegundos, mantener Trim y distinguir la medición mono y estéreo |
| DSP-05 | Integrar freno, inestabilidad de motor, empalme, azimut, reversa, válvula, inserto interno, muelles y controles de directo |
| Miel | Aprobar los 30 potes de cabezales, la placa Metal al 80 %, el rack verde envejecido y las 17 escenas |

Las versiones de escucha permiten probar el sonido fuera del DAW. La grabación de tomas y la reproducción de audio del navegador permanecen en ese banco privado.
