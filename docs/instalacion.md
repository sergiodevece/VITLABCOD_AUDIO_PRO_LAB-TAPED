# Instalación privada · 1.0.0 RC1 AUfix

**El Mac de validación ya tiene instalado el AU corregido.** En ese equipo puedes pasar directamente a las [pruebas en Logic](validacion.md#protocolo-de-aceptación-en-estudio).

Para una instalación nueva en Mac, el kit de referencia es `LAB-TAPED-1.0.0-RC1-macOS-Universal-AUfix.zip`. El VST3 de Windows conserva su entrega RC1. Comprueba los archivos con el manifiesto del paquete correspondiente. Los hashes históricos de RC1 y la variante archivada RC2 pertenecen a entregas distintas.

Extrae la carpeta completa, cierra el DAW y conserva cualquier versión anterior fuera de las carpetas que explora el anfitrión. Consulta la [lista de entregables de Codex](rc1-aufix.md#identificación-de-la-entrega-privada).

## Mac · Intel y Apple Silicon

Objetivo mínimo de compilación macOS 12. Los dos formatos llevan las arquitecturas x86_64 y arm64. La firma ad hoc permite comprobar la integridad local. La identidad del desarrollador y la notarización quedan pendientes.

1. Sigue las instrucciones del kit AUfix para instalar ambos formatos en tu cuenta. Si ya hay una copia corregida y validada, consérvala.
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

1. Ejecuta `Validar.cmd` en la carpeta extraída. Comprueba SHA-256 mediante PowerShell y prueba el binario de esa carpeta. Guarda el informe de la ruta que muestra la consola.
2. Copia **la carpeta entera** `LAB-TAPED.vst3` a `%CommonProgramFiles%\VST3\`. Debe conservar `Contents\x86_64-win\LAB-TAPED.vst3` y `Contents\Resources\`. Es posible que Windows solicite permisos de escritura.
3. Ejecuta una nueva exploración en tu DAW de 64 bits. Abre LAB-TAPED como efecto de audio.
4. Si aparece la vista básica Win32, comprueba la disponibilidad de [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) y abre otra vez el editor. La vista de respaldo ofrece los parámetros en ocho bancos. El perfil local de WebView2 se crea bajo `%LOCALAPPDATA%\VITLABCOD\LAB-TAPED\WebView2`.

El plugin y el anfitrión de prueba de Windows se entregan sin firma Authenticode. El cargador de WebView2 conserva la de Microsoft. Si el sistema impide la ejecución, guarda el diagnóstico y mantén activadas sus protecciones.

## Retirar o sustituir

Cierra el DAW y mueve únicamente los paquetes LAB-TAPED instalados fuera de las rutas anteriores. Si procede, recupera tu copia anterior y vuelve a analizar los plugins. Si falla la carga, registra la versión del sistema, arquitectura, DAW, formato, frecuencia, bloque y mensaje de error. [Protocolo de prueba](validacion.md) · [Portada](../README.md)
