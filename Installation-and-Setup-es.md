[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía cubre la instalación de CyberSnap, la configuración del primer uso y cómo mantenerlo actualizado.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 versión 2004 (compilación 19041) o posterior |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 2 GHz o equivalente |
| **Memoria** | 4 GB |
| **Espacio en disco** | ~500 MB más espacio para capturas |
| **Entorno de ejecución** | Runtime de escritorio .NET 10 incluido |
| **Privilegios** | Usuario estándar |

## Métodos de instalación

### Instalador (recomendado)
1. Descarga `CyberSnap-Setup-{version}.exe` desde [Releases](https://github.com/CyberGems/CyberSnap/releases/latest)
2. Ejecútalo como tu usuario normal de Windows (**no se requieren permisos de administrador ni elevación de UAC**) y sigue el asistente:
   - Elige el directorio de instalación (`%LocalAppData%\Programs\CyberSnap` por defecto)
   - Tareas opcionales: **Iniciar con Windows** (desmarcada por defecto), acceso directo en el escritorio, acceso directo **CyberSnap Editor** en el escritorio (`--editor`)
   - Las entradas del Menú Inicio (CyberSnap + CyberSnap Editor) se crean siempre
3. Inicia CyberSnap al terminar

El asistente de instalación ofrece inglés, español, alemán, francés, italiano y portugués de Brasil, al igual que los idiomas de la interfaz.

A partir de la versión 1.20.1, la instalación es por usuario. **Si tienes una instalación anterior para todos los usuarios en Program Files, desinstala esa copia antes de cambiar a este instalador.** Eliminar la instalación antigua de todo el equipo puede requerir aprobación de administrador; el nuevo instalador no la migra en su ubicación actual.

### WinGet (Windows Package Manager)

Instala desde la fuente oficial de paquetes de Windows:

```powershell
winget install --id CyberGems.CyberSnap --exact --source winget
```

WinGet ejecuta el mismo instalador Inno Setup por usuario, así que no se requieren permisos de administrador. Usa `winget upgrade --id CyberGems.CyberSnap --exact` para actualizar, `winget show --id CyberGems.CyberSnap --exact` para consultar la versión publicada y `winget uninstall --id CyberGems.CyberSnap --exact` para desinstalar. Para instalaciones desatendidas, añade `--silent --accept-package-agreements --accept-source-agreements`.

Cada versión llega a WinGet solo después de la revisión de los moderadores. Por eso la versión publicada puede ir por detrás de [Releases](https://github.com/CyberGems/CyberSnap/releases/latest); instala desde la última versión si necesitas de inmediato la compilación más reciente.

### Qué hace el instalador
- Copia los archivos del programa al directorio de instalación
- Registra la asociación de archivos `.csnp` para el usuario actual (`CyberSnap.Project` → `"<exe>" "%1"`, icono tomado del exe)
- Crea accesos directos en el Menú Inicio para el usuario actual (CyberSnap, CyberSnap Editor)
- Crea accesos directos en el escritorio (solo si se eligen las tareas)
- Escribe el mismo valor de inicio `HKCU\...\Run` que el interruptor de la app. La tarea de inicio está desmarcada en instalaciones nuevas; marcarla activa el inicio automático y dejarla desmarcada lo mantiene desactivado. Las actualizaciones nunca eliminan ni recrean el registro, así que un cambio hecho después en Configuración sigue vigente.
- Registra una entrada de desinstalación de Inno Setup para el usuario actual. `CyberSnap.exe --uninstall` delega en ese desinstalador.

### ZIP portable (sin instalador)
Releases también incluye un ZIP portable:
1. Descárgalo y extráelo en cualquier carpeta
2. Ejecuta `CyberSnap.exe` directamente

> El ZIP no requiere instalación, pero la configuración, los datos de la galería y los registros siguen estando en `%APPDATA%\CyberSnap`. Al extraerlo no se crean accesos directos ni asociaciones de archivos gestionados por el instalador. El inicio automático está desactivado por defecto en las versiones portátiles; el interruptor **Iniciar con Windows** en Configuración es la única forma de registrarlo.

### Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen la primera vez que ejecutas el instalador de CyberSnap; esto es esperado hasta que Windows construya suficiente reputación para el archivo. Lo mismo puede aparecer al iniciar la versión portable.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

> SmartScreen es independiente de UAC. El instalador por usuario no solicita elevación de administrador.

---

## Primer arranque

En el primer inicio, CyberSnap abre la configuración rápida de tres pasos. Puedes volver a abrirla en cualquier momento desde **Configuración → General → Sistema → Configuración rápida** con **Mostrar configuración rápida**:

1. **Bienvenida**: idioma, tema y tinte de acento
2. **Captura y guardado**: atajo principal, preset posterior a la captura e interruptor de guardar en archivo
3. **Listo**: consejos rápidos y una opción para abrir Configuración

Usa **Omitir**, el botón de cerrar, `Esc` o `Alt+F4` para salir antes. Cualquier salida guarda tus elecciones y marca la configuración como completada la primera vez. El comportamiento de captura, las superposiciones, el sonido, la carpeta de guardado y el resto de atajos siguen en Configuración.

Al volver a abrir la configuración rápida se muestran tus valores actuales y nunca se borran ajustes ni datos hechos fuera de ella.

---

## Actualizaciones

CyberSnap puede buscar versiones nuevas poco después de iniciarse. El interruptor **Avisos de actualización** está en Configuración y viene activado por defecto.

El aviso flotante identifica CyberSnap y muestra todas las novedades en un panel con barra vertical. Los botones de acción permanecen visibles bajo las notas y la versión instalada aparece junto a la actualización disponible.

1. Pulsa **Ver en GitHub**, elige **Omitir versión** o **Más tarde**, o inicia la descarga con **Actualizar ahora**.
2. El aviso muestra el progreso. Elige **Cancelar descarga** o **Descargar en segundo plano**. El botón compacto de flecha hacia abajo del menú de la bandeja o del widget vuelve a abrir el aviso.
3. En la edición instalada, elige **Más tarde** o **Reiniciar para actualizar**. En la edición portátil, elige **Más tarde** o **Abrir carpeta de descarga** para encontrar el ZIP y reemplazar tu copia portátil manualmente.

### Actualización manual
- Elige **Buscar ahora** en Acerca de o usa **Buscar actualizaciones...** en un submenú de Ayuda. Acerca de muestra el resultado y abre el aviso flotante si hay una versión más reciente.
- También puedes descargar el instalador o el ZIP desde la [última versión](https://github.com/CyberGems/CyberSnap/releases/latest). Un instalador por usuario puede actualizar una instalación por usuario existente. Al cambiar desde una instalación anterior en Program Files, desinstala primero esa copia de todo el equipo.
- Si instalaste con WinGet, ejecuta `winget upgrade --id CyberGems.CyberSnap --exact`. WinGet solo ofrece versiones ya publicadas en la fuente comunitaria, así que es posible que todavía no ofrezca la última versión de GitHub.

---

## Configuración del inicio automático

### Activar/desactivar
- **Configuración → General → Sistema → Iniciar con Windows** (desactivado por defecto en perfiles nuevos y en versiones portátiles o de desarrollo; el instalador ofrece la elección inicial para instalaciones)
- O bien: Configuración de Windows → Aplicaciones → Inicio → activa o desactiva CyberSnap

### Cómo funciona
El interruptor de la app escribe y elimina este valor:
```
HKCU\Software\Microsoft\Windows\CurrentVersion\Run  →  "CyberSnap" = "<exe path>"
```
El instalador escribe y elimina el mismo valor, así que no hay un acceso directo duplicado en la carpeta Inicio. Windows inicia CyberSnap al iniciar sesión sin elevación. El valor del registro es la fuente de verdad: al iniciarse y al abrir Configuración, la app actualiza su preferencia guardada para coincidir con lo registrado en Windows. Al desinstalar se elimina el valor incluso si el inicio automático se activó después desde la app.

---

## Asociaciones de archivos

El instalador registra solo **`.csnp`** (proyectos de CyberSnap): al hacer doble clic se abre el archivo en el editor.

Los archivos de imagen no tienen integración con el shell. Para editar una imagen externa:
- Arrástrala y suéltala sobre el editor, o
- Ejecuta `CyberSnap.exe --editor "path\to\image.png"`, o
- Abre el editor sin más (`CyberSnap.exe --editor`) y usa Abrir / Pegar / Nuevo lienzo

---

## Desinstalación

### Desinstalación estándar
1. Configuración de Windows → Aplicaciones → Aplicaciones instaladas
2. Busca CyberSnap → **Desinstalar**, o ejecuta `CyberSnap.exe --uninstall`. Ambas opciones usan el desinstalador de Inno Setup registrado para el usuario actual.
3. Si CyberSnap sigue abierto, elige **Salir** en el menú del icono de la bandeja y haz clic en **Reintentar**. El desinstalador espera a que se cierre la app antes de eliminar archivos.

Si instalaste con WinGet, `winget uninstall --id CyberGems.CyberSnap --exact` usa el mismo desinstalador registrado. La configuración, los datos de la galería y las capturas se conservan.

### Qué se elimina
- Archivos del programa instalados y directorio de instalación
- Accesos directos del Menú Inicio y del escritorio
- Claves de asociación de archivos `.csnp`
- Entrada de desinstalación en el registro
- Valor de inicio `HKCU\...\Run`

### Qué se conserva
- `%APPDATA%\CyberSnap` — configuración, datos de la galería, registros (bórralo manualmente para una limpieza completa; la app recrea los valores predeterminados en el siguiente inicio)
- Tu carpeta de capturas/grabaciones (`%USERPROFILE%\Pictures\CyberSnap` por defecto)
