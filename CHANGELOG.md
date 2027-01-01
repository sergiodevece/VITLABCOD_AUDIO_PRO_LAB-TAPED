# Historial de LAB-TAPED

## 1.0.0 RC1 AUfix · Referencia oficial · 1 de enero de 2027

- [Codex validó el AU corregido en el M5](docs/rc1-aufix.md). `auval` pasó en arm64 nativo y x86_64 mediante Rosetta, con 94/94 parámetros y 75/75 conversiones de texto.
- El único archivo fuente modificado fue `au/Unit.cpp`. Las 17 escenas coinciden bit a bit con RC1 en 9.792.000 muestras por arquitectura. Se conservan DSP-05 Miel, el frontal y ambos VST3.
- Pasaron la automatización, la persistencia, la reapertura del editor y `Validar.command`. Persisten 18 avisos de búferes. Las 24 pruebas de equivalencia adicionales por arquitectura pasaron.
- La referencia pasa a pruebas de estudio en Logic Pro. Quedan pendientes Intel físico, Windows, Developer ID y notarización.

## AUv2 1.0.1 RC2 · Alternativa archivada · 1 de enero de 2027

La [RC2](docs/au-rc2.md) exploró una corrección independiente de los selectores y la memoria compartida. Sus ensayos se realizaron en Linux. La versión seleccionada tras las pruebas en macOS es **RC1 AUfix**.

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
