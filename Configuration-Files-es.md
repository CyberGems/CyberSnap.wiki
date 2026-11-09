[English](Configuration-Files) · **Español**

# Archivos de configuración

CyberSnap almacena toda la configuración, los datos de la galería y los diagnósticos en archivos locales. Este documento describe las ubicaciones reales, verificadas con la implementación.

> **Raíz de datos de la aplicación:** los ajustes, los datos de la galería y los diagnósticos viven en **`%APPDATA%\CyberSnap`** (AppData móvil), tanto si la app se ejecuta instalada, desde el ZIP portable o desde una compilación de desarrollo. Las copias de seguridad automáticas usan una subcarpeta por defecto; las carpetas personalizadas de respaldos y capturas pueden estar en otro sitio. **No hay modo portable** ni distribución `portable.txt` / `.\Data`.

---

## Ubicaciones de archivos

| Dato | Ubicación |
|---|---|
| **Ajustes** | `%APPDATA%\CyberSnap\settings.json` |
| **Copias de seguridad automáticas** | `%APPDATA%\CyberSnap\backups\` por defecto, o la carpeta personalizada elegida en Respaldo y Datos |
| **Almacén de la Galería** | `%APPDATA%\CyberSnap\gallery\gallery.db` (SQLite; `cache\thumbs`, `cache\video-thumbs`) |
| **Índice de búsqueda de imágenes** | `%APPDATA%\CyberSnap\history\image_search_index.db` (+ `.json`) |
| **Imágenes de captura** | `%USERPROFILE%\Pictures\CyberSnap\` (configurable; subcarpetas `Videos\` y `GIFs\` para las grabaciones) |
| **Registros** | `%APPDATA%\CyberSnap\logs\CyberSnap-YYYYMMDD.log` |
| **ffmpeg** | `%APPDATA%\CyberSnap\ffmpeg.exe` (ubicación de respaldo opcional proporcionada por el usuario) |

Las ubicaciones heredadas (`%Pictures%\CyberSnap History`, `%APPDATA%\CyberSnap\history\history.db`) y los índices JSON heredados (`index.json`, `ocr_index.json`, `color_index.json`) se migran **desde** ellas automáticamente y nunca se vuelven a crear.

---

## Archivo de ajustes

**Archivo:** `%APPDATA%\CyberSnap\settings.json`

Contiene todas las opciones configurables por el usuario, además de los logros (rachas, recuentos), los archivos/colores recientes y las credenciales de subida (ver más abajo).

> ⚠️ No edites este archivo mientras CyberSnap esté en ejecución. Los cambios podrían sobrescribirse.

Exportar desde Configuración → Respaldo y Datos → Copia de seguridad manual escribe `CyberSnap-settings.json` **con las claves API y las contraseñas censuradas**.

### Copias de seguridad automáticas

Las copias gestionadas contienen los ajustes y los logros, excluyen las credenciales, las capturas y las grabaciones, y llevan una suma de comprobación de integridad. Sus nombres usan la hora local, por ejemplo `CyberSnap-backup-2026-10-20_07-39-11.json`; un sufijo numérico corto gestiona las copias del mismo segundo. Los nombres de respaldo antiguos siguen siendo compatibles.

Antes de restaurar, CyberSnap crea una copia verificada `CyberSnap-recovery-...json`. La copia de recuperación más reciente se conserva aparte del límite normal de retención configurado. Restaura las copias gestionadas desde **Copias de seguridad automáticas → Copias disponibles**. Consulta [Configuración → Respaldo y Datos](Settings#backup--data) para los horarios, la retención y la importación/exportación manual.

### Preferencias del portapapeles

Cada tipo de resultado tiene su propio ajuste. Cambiar uno deja intactos los otros cinco.

| Ajuste | Tipo de resultado | Predeterminado |
|---|---|---|
| `ImageAutoCopyToClipboard` | Capturas | `true` |
| `OcrAutoCopyToClipboard` | Texto de OCR reconocido | `false` |
| `ScanAutoCopyToClipboard` | Contenido de QR/código de barras | `false` |
| `VideoAutoCopyToClipboard` | Archivo MP4 | `false` |
| `GifAutoCopyToClipboard` | Archivo GIF | `false` |
| `ColorDetailAutoCopy` | Color elegido en el formato favorito | `true` |

`OcrShowResultWindow`, `ScanShowResultWindow` y `ShowColorDetailWindow` controlan las ventanas de resultados correspondientes. La interfaz mantiene al menos una entrega activada para cada herramienta: ocultar su ventana activa su autocopia y desactivar su autocopia activa su ventana.

---

## Almacén de la Galería

**Archivos:** `gallery\gallery.db` (SQLite, mediante `Microsoft.Data.Sqlite`) más las cachés de miniaturas en `cache\`. Las instalaciones actuales no tienen `history.db`.

Contiene:
- Metadatos de captura (fecha, origen, dimensiones, ruta del archivo) de imágenes, GIFs y vídeos
- Texto extraído con OCR, resultados de códigos de barras/QR, colores elegidos (tablas SQLite `ocr_entries`, `code_entries`, `color_entries`)
- Miniaturas de vídeo de FFmpeg en `cache\`

Los **archivos** de captura en sí viven solo en la carpeta de guardado configurada, nunca dentro del almacén.

---

## Protección de credenciales

No hay `vault.dat`. La protección tiene dos capas:

- **Tus claves** (Client-ID de Imgur, claves API de ImgBB / Share, bearer del webhook, contraseñas FTP/SFTP, claves/tokens de S3, clave de Google Translate) están **cifradas con DPAPI** (ámbito `CurrentUser` + entropía de la app, prefijo `dpapi:v1:`) **dentro de `settings.json`**. Solo se descifran para el mismo usuario de Windows en el mismo equipo.
- **Las claves compartidas integradas** (las claves de ImgBB / Share de serie) son textos cifrados **AES-GCM** incrustados en la app y se descifran en tiempo de ejecución.

---

## Archivos de captura

### Capturas
Se guardan en la carpeta de capturas configurada (por defecto `%USERPROFILE%\Pictures\CyberSnap\`, con subcarpetas `yyyy-MM` opcionales) usando el patrón de nombre de archivo de Configuración → General → Guardado. Cada tipo se puede activar o desactivar por separado (imágenes, MP4, GIF), con un aviso opcional de preguntar cada vez.

### Grabaciones
Se guardan en `Videos\` (MP4) y `GIFs\` (GIF) dentro de la carpeta de guardado.

---

## Archivos de registro

- `CyberSnap-YYYYMMDD.log` — un archivo por día
- Conserva los últimos **30** archivos; un archivo de más de **5 MB** se recorta a sus últimas 5000 líneas
- Las líneas de registro censuran los secretos automáticamente (`[redacted]`)

### Niveles de registro
| Nivel | Descripción |
|---|---|
| **Error** | Problemas críticos que requieren atención |
| **Advertencia** | Problemas no críticos |
| **Info** | Registro del funcionamiento general |
| **Depuración** | Información de diagnóstico detallada (si está activado) |

---

## Respaldar tus datos

Para respaldar todos los datos de CyberSnap:
1. Cierra CyberSnap
2. Copia toda la carpeta `%APPDATA%\CyberSnap`
3. (Opcional) Copia tu carpeta de capturas
4. Guarda el respaldo en un lugar seguro

Para restaurar:
1. Cierra CyberSnap
2. Reemplaza la carpeta con tu respaldo
3. Inicia CyberSnap

(O usa Configuración → Respaldo y Datos → Exportar/Importar solo para los ajustes + logros; las exportaciones censuran las claves API.)

---

## Restablecer los datos

### Restablecer ajustes
Configuración → Respaldo y Datos → **Restablecer** (botón rojo, triple confirmación), o elimina `settings.json`. CyberSnap recrea los valores por defecto en el siguiente inicio.

### Restablecer la Galería
Elimina la carpeta `%APPDATA%\CyberSnap\gallery`. CyberSnap crea un almacén nuevo vacío en el siguiente inicio.

### Restablecimiento completo
Elimina toda la carpeta `%APPDATA%\CyberSnap`. CyberSnap recrea todos los archivos con los valores por defecto en el siguiente inicio.

> ⚠️ El restablecimiento completo elimina todos los ajustes, los datos de la galería y las credenciales. Haz un respaldo antes si hace falta (nota: los ajustes exportados censuran las claves API, así que vuelve a introducirlas a mano después).
