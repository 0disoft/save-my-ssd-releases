# Save My SSD

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-Hans.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [Français](README.fr.md)

Windows x64 · Linux x86-64 | [Última versión](https://github.com/0disoft/save-my-ssd-releases/releases/latest) · [Código fuente](https://github.com/0disoft/save-my-ssd) · [GPL-3.0-only](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.txt)

Extensión de navegador que diagnostica las escrituras de almacenamiento de los sitios web. En Chrome también permite ajustar el intervalo de autoguardado de borradores en campos de texto compatibles. Firefox admite diagnóstico. Las estadísticas pueden diferir del volumen real de escritura en el SSD.

## Instalación

Cierra Firefox y cualquier ventana de Chrome for Testing abierta por este instalador, y ejecútalo como usuario normal. No se requiere iniciar sesión en GitHub ni herramientas de desarrollo. Se necesita conexión a internet y espacio libre para descargar el navegador.

**Windows** · Ejecuta [SaveMySSD-Setup.exe](https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe) o el siguiente comando en PowerShell. El instalador EXE no cuenta con firma de código de Windows.

```powershell
$f=Join-Path $env:TEMP ("sms-"+[guid]::NewGuid()+".exe"); Invoke-WebRequest -UseBasicParsing https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/SaveMySSD-Setup.exe -OutFile $f -ErrorAction Stop; & $f
```

**Linux** · Para escritorios x86-64 con sesión de usuario de systemd. Usa bibliotecas de escritorio estándar junto con `tar` y `xz`. En Ubuntu, las bibliotecas NSS, NSPR y ALSA faltantes pueden descargarse con APT en una carpeta de usuario.

```sh
f=$(mktemp) && curl -fL https://github.com/0disoft/save-my-ssd-releases/releases/latest/download/save-my-ssd-linux-amd64 -o "$f" && chmod +x "$f" && "$f"
```

- **Modo predeterminado**: Activa el modo de desarrollador y carga la extensión en un perfil dedicado de Google Chrome for Testing. No importa inicios de sesión ni ajustes del Chrome habitual. Después, usa el acceso directo **Save My SSD** del escritorio de Windows o del menú de aplicaciones de Linux.
- **Chrome habitual (`-regular`)**: Añade `-regular` en la primera ejecución para instalar en el perfil `Default` del Google Chrome ya instalado. La primera vez debes activar manualmente el modo de desarrollador y elegir la ruta indicada con **Cargar descomprimida**.
- **Firefox**: Instala el XPI firmado por Mozilla. Si se encuentra un único perfil predeterminado de Firefox, se reutiliza; en caso contrario se crea un perfil dedicado y, si hace falta, se descarga Firefox desde Mozilla. En Windows puede requerirse aprobación de administrador.
- **Opciones adicionales**: `-isolated` usa también un perfil separado para Firefox y `-no-open` no abre la ventana al terminar la instalación. Concede acceso a sitios y activa el ajuste automático directamente desde la ventana emergente de la extensión.

## Actualizaciones automáticas

El Programador de tareas de Windows o el temporizador de usuario de systemd en Linux comprueba versiones públicas cada 30 minutos. Chrome for Testing y Firefox actualizan la extensión con las ventanas cerradas; el Chrome habitual aplica las actualizaciones en ejecución. Detén cualquier tarea creada por un instalador anterior para evitar duplicados.

| Plataforma | Ejecutable instalado |
|---|---|
| Windows | `%LOCALAPPDATA%\SaveMySSD\Public\save-my-ssd.exe` |
| Linux | `~/.local/share/save-my-ssd/save-my-ssd` |

Consulta los resultados en `updates.log` dentro de la misma carpeta. Usa `-update` para comprobar de inmediato y `-stop` para eliminar la tarea de actualización y los accesos directos sin borrar navegadores ni perfiles. En instalaciones aisladas, añade también `-isolated`.

## Privacidad y alcance

Los instaladores y extensiones se descargan desde GitHub, y los navegadores necesarios desde Google y Mozilla. Los ajustes y las estadísticas observadas se guardan en el dispositivo. Este repositorio es solo para distribución y no incluye el código fuente original ni las claves de firma.
