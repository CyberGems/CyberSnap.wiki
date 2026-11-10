[English](Installation-and-Setup) · **Español**

# Instalación y configuración

Esta guía cubre la instalación de CyberSnap, la configuración del primer uso y cómo mantenerlo actualizado.

---

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **SO** | Windows 10 (compilación 19041) o posterior, incluido Windows 11 |
| **Arquitectura** | x64 para el instalador y el ZIP portable publicados |
| **Runtime** | .NET 10 Desktop Runtime incluido; no se requiere instalación por separado |
| **Espacio en disco** | Espacio para la app extraída, el runtime y FFmpeg incluidos, más tus capturas |

---

## Métodos de instalación

### Instalador (recomendado)
1. Descarga `CyberSnap-Setup-{version}.exe` desde [Releases](https://github.com/CyberGems/CyberSnap/releases/latest)
2. Ejecútalo como tu usuario normal de Windows (**no se requieren permisos de administrador ni elevación de UAC**) y sigue el asistente:
   - Elige el directorio de instalación (`%LocalAppData%\Programs\CyberSnap` por defecto)
   - Tareas opcionales: **Iniciar con Windows**, acceso directo en el escritorio, acceso directo **CyberSnap Editor** en el escritorio (`--editor`)
   - Las entradas del Menú Inicio (CyberSnap + CyberSnap Editor) se crean siempre
3. Inicia CyberSnap al terminar

A partir de la versión 1.20.1, la instalación es por usuario. **Si tienes una instalación anterior para todos los usuarios en Program Files, desinstala esa copia antes de cambiar a este instalador.** Eliminar la instalación antigua de todo el equipo puede requerir aprobación de administrador; el nuevo instalador no la migra en su ubicación actual.

### Qué hace el instalador
- Copia los archivos del programa al directorio de instalación
- Registra la asociación de archivos `.csnp` para el usuario actual (`CyberSnap.Project` → `"<exe>" "%1"`, icono tomado del exe)
- Crea accesos directos en el Menú Inicio para el usuario actual (CyberSnap, CyberSnap Editor)
- Crea accesos directos en el escritorio (solo si se eligen las tareas)
- Usa el mismo valor de inicio `HKCU\...\Run` que el interruptor de la app. La tarea del instalador marcada o desmarcada se aplica al primer inicio; los cambios posteriores hechos en la app siguen vigentes.
- Registra una entrada de desinstalación de Inno Setup para el usuario actual. `CyberSnap.exe --uninstall` delega en ese desinstalador.

### ZIP portable (sin instalador)
Releases también incluye un ZIP portable:
1. Descárgalo y extráelo en cualquier carpeta
2. Ejecuta `CyberSnap.exe` directamente

> El ZIP no requiere instalación, pero la configuración, los datos de la galería y los registros siguen estando en `%APPDATA%\CyberSnap`. Al extraerlo no se crean accesos directos ni asociaciones de archivos gestionados por el instalador. La app todavía puede registrar el inicio automático para el usuario actual según su ajuste Iniciar con Windows.

### Windows SmartScreen

Windows puede mostrar un aviso de SmartScreen la primera vez que ejecutas el instalador de CyberSnap; esto es esperado hasta que Windows construya suficiente reputación para el archivo. Lo mismo puede aparecer al iniciar la versión portable.

Para continuar:

1. Haz clic en **Más información**.
2. Haz clic en **Ejecutar de todos modos**.

> SmartScreen es independiente de UAC. El instalador por usuario no solicita elevación de administrador.

---

## Asistente de configuración

En el primer inicio (o en cualquier momento desde Configuración → General → Sistema → Asistente de configuración), un asistente de 5 pasos te guía por:

1. **Apariencia** — Idioma y tema visual
2. **Captura** — Comportamiento y superposiciones
3. **Guardado** — Pasos posteriores a la captura y archivos
4. **Atajos** — Tus atajos (solo Selección de área viene asignado por defecto)
5. **Listo** — Revisa y termina

Volver a ejecutar el asistente nunca borra los ajustes hechos fuera de él.

---

## Actualización automática

CyberSnap comprueba el feed de releases de GitHub una vez poco después del inicio (interruptor: `AutoCheckForUpdates`, activado por defecto):

1. Cuando hay una actualización disponible, aparece una notificación silenciosa (14 s) con un vistazo a las notas de la versión
2. Al hacer clic en la notificación se abre la sección de actualización de Acerca de. Las acciones se alinean a la derecha en este orden: **Ver release**, **Omitir esta versión** y **Actualizar ahora**.
3. La descarga obtiene el instalador con indicador de progreso; la instalación pide confirmación de nuevo antes de que CyberSnap se cierre para poder reemplazarlo
4. **Omitir esta versión** silencia esa release (sin notificación, insignia del widget ni LED de la bandeja) hasta que aparezca una versión más nueva; la comprobación manual desde Acerca de siempre informa

> No hay opciones de canal (pre-release), intervalo ni descarga automática, solo el interruptor de activado/desactivado.

### Actualización manual
- Ventana Acerca de → **Buscar actualizaciones...** (también accesible desde cada submenú de Ayuda)
- O descarga el instalador/ZIP más reciente desde releases. Un instalador por usuario puede actualizar una instalación por usuario existente. Al cambiar desde una instalación anterior en Program Files, desinstala primero esa copia de todo el equipo.

---

## Configuración del inicio automático

### Activar/desactivar
- **Configuración → General → Sistema → Iniciar con Windows** (activado por defecto con ajustes nuevos de la app; una elección explícita del instalador tiene prioridad en el primer inicio)
- O bien: Configuración de Windows → Aplicaciones → Inicio → activa o desactiva CyberSnap

### Cómo funciona
El interruptor de la app escribe:
```
HKCU\Software\Microsoft\Windows\CurrentVersion\Run  →  "CyberSnap" = "<exe path>"
```
El instalador y la app usan este mismo valor, así que no hay un acceso directo duplicado en la carpeta Inicio. Windows inicia la app al iniciar sesión sin elevación. Al desinstalar se elimina el valor incluso si el inicio automático se activó después desde la app.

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

### Qué se elimina
- Archivos del programa instalados y directorio de instalación
- Accesos directos del Menú Inicio y del escritorio
- Claves de asociación de archivos `.csnp`
- Entrada de desinstalación en el registro
- Valor de inicio `HKCU\...\Run`

### Qué se conserva
- `%APPDATA%\CyberSnap` — configuración, datos de la galería, registros (bórralo manualmente para una limpieza completa; la app recrea los valores predeterminados en el siguiente inicio)
- Tu carpeta de capturas/grabaciones (`%USERPROFILE%\Pictures\CyberSnap` por defecto)
