# Instalación privada · LAB-TAPED 1.0.1 UI01

El Mac de validación ya tiene instalados el AU y el VST3 de [1.0.1 UI01](ui01.md). Codex cotejó los nueve archivos instalados con el kit de macOS. SerxDev aprobó el AU en Logic Pro.

**Identifica el kit por su nombre completo y coteja los archivos instalados con los originales de UI01.** UI01 y la [RC2 archivada](au-rc2.md) registran el mismo número de AU, 1.0.1 (`0x10001`). Los hashes de la RC1 original y los de RC1 AUfix también corresponden a otros paquetes.

## Proyectos de RC1

**Duplica el proyecto de Logic antes de guardarlo con UI01.** Al abrir un estado de RC1, cada cabezal toma como referencia el valor de TIEMPO guardado. La prueba de migración se efectuó en anfitriones de ensayo. Mantén el original si quieres poder volver a RC1.

| Estado del plugin | RC1 AUfix | UI01 | Prueba de migración de Codex |
|---|---:|---:|---|
| AUv2 | 380 bytes | 392 bytes | ClassInfo del AU validado |
| VST3 | 388 bytes | 400 bytes | 17 estados generados con el VST3 de RC1 |

Los 12 bytes adicionales guardan tres referencias de 32 bits. RC1 desconoce el estado ampliado. Restaurar los plugins deja intactos los proyectos guardados con UI01 y no los convierte a RC1.

Para una instalación nueva, extrae el kit UI01 completo, cierra el DAW y conserva cualquier versión anterior fuera de las carpetas que explora el anfitrión.

## Mac · Intel y Apple Silicon

Los dos formatos llevan las arquitecturas x86_64 y arm64. La firma ad hoc permite comprobar la integridad local. La identidad del desarrollador y la notarización quedan pendientes.

1. Sigue las instrucciones del kit UI01 para instalar ambos formatos en tu cuenta.
2. Para la instalación manual, abre Ir → Ir a la carpeta en Finder. Copia `LAB-TAPED.component` a `~/Library/Audio/Plug-Ins/Components/` para Logic Pro. Para un anfitrión VST3, copia `LAB-TAPED.vst3` a `~/Library/Audio/Plug-Ins/VST3/`.
3. Con los dos formatos instalados, abre `Validar.command`. Anota dónde guarda el informe de integridad, auval y los dos anfitriones de prueba. Los ensayos se ejecutan sin reproducir audio por los monitores.
4. Abre Logic Pro y revisa el Gestor de módulos. Localiza **VITLABCOD Audio Pro** y **LAB-TAPED**. Si no aparece, solicita un nuevo análisis del componente. Para la prueba VST3 utiliza un DAW que cargue VST3.

Si has instalado solo el Audio Unit puedes comprobarlo en Terminal.

```sh
/usr/bin/codesign --verify --strict --verbose=2 "$HOME/Library/Audio/Plug-Ins/Components/LAB-TAPED.component"
/usr/bin/auval -v aufx Tp05 VtLC
```

Si macOS bloquea el archivo, conserva el aviso. La entrega privada de fuentes permite compilar localmente con las herramientas de Apple. Los scripts de instalación conservan la configuración de seguridad del sistema.

## Windows x64

El VST3 y el validador se han compilado e inspeccionado. Los pasos siguientes forman parte de la prueba pendiente en Windows.

1. Ejecuta `Validar.cmd` en la carpeta extraída. Comprueba SHA-256 mediante PowerShell y prueba el binario de esa carpeta. Guarda el informe de la ruta que muestra la consola.
2. Copia **la carpeta entera** `LAB-TAPED.vst3` a `%CommonProgramFiles%\VST3\`. Debe conservar `Contents\x86_64-win\LAB-TAPED.vst3` y `Contents\Resources\`. Es posible que Windows solicite permisos de escritura.
3. Ejecuta una nueva exploración en tu DAW de 64 bits. Abre LAB-TAPED como efecto de audio.
4. Si aparece la vista básica Win32, comprueba la disponibilidad de [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) y abre otra vez el editor. La vista de respaldo ofrece los parámetros en ocho bancos. El perfil local de WebView2 se crea bajo `%LOCALAPPDATA%\VITLABCOD\LAB-TAPED\WebView2`.

El plugin y el anfitrión de prueba de Windows se entregan sin firma Authenticode. El cargador de WebView2 conserva la de Microsoft. Si el sistema impide la ejecución, guarda el diagnóstico y mantén activadas sus protecciones.

## Retirar o sustituir

Para volver de UI01 a RC1 AUfix en el Mac de pruebas, cierra los anfitriones, extrae el respaldo privado y sigue sus instrucciones de integridad, comprobación y restauración. El procedimiento conserva UI01 y se detiene si encuentra otra versión. Codex ensayó la reversión en una biblioteca simulada. Vuelve a analizar los plugins y abre la copia del proyecto correspondiente a la versión que has recuperado.

Para retirar el plugin manualmente, cierra el DAW y mueve solo los paquetes LAB-TAPED instalados fuera de las rutas anteriores. Si falla la carga, registra la versión del sistema, arquitectura, DAW, formato, frecuencia, bloque y mensaje de error.

[Protocolo de prueba](validacion.md) · [Portada](../README.md)
