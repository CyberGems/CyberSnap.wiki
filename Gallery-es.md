[English](Gallery) · **Español**

# Galería

La ventana **Galería** es el hogar con búsqueda de todo lo que conserva CyberSnap: capturas, **grabaciones MP4, grabaciones GIF**, resultados de OCR, escaneos de códigos de barras y colores elegidos. Puede abrirse independientemente del Editor. Se centra en el monitor desde el que la abriste, incluso si mueves el puntero durante la carga. Debajo se encuentra el almacén SQLite de la Galería (`gallery.db`).

---

## Tipos de historial

| Tipo | Descripción |
|---|---|
| **Capturas** | Todas las imágenes fijas capturadas |
| **Vídeos (MP4)** | Grabaciones de pantalla, con miniaturas generadas con ffmpeg |
| **GIFs** | Grabaciones GIF animadas |
| **Resultados de OCR** | Texto extraído de imágenes (etiqueta `OCR`) |
| **Códigos de barras/QR** | Códigos escaneados y su contenido (etiqueta `QR`) |
| **Colores** | Colores elegidos con la herramienta Selector de color (etiqueta `CLR`) |

---

## Interfaz de la Galería

### Pestañas de categoría
Una barra de pestañas estilo CyberPaste cambia entre vistas (cada pestaña muestra una píldora de recuento):
- **Todo** — feed unificado de todos los tipos con etiquetas por tarjeta, desplazamiento infinito y grupos de fecha plegables con recuentos de elementos
- **Imágenes** — solo capturas, con el cuadro de búsqueda de imágenes
- **Vídeos/GIFs** — solo grabaciones (ver más abajo)
- **Texto** — resultados de OCR; **Colores** — colores elegidos; **Códigos** — escaneos de códigos de barras/QR

### Tarjetas y etiquetas
- Miniatura, hora de la captura (relativa, p. ej. «hace 2 h», en inglés y español) y una etiqueta de tipo (`VID` rosa para vídeo, `GIF`, `OCR`, `QR`, `CLR`)
- Los vídeos y los GIF llevan una **superposición de reproducción**; las miniaturas de vídeo se extraen con ffmpeg (480 px de ancho) con un marcador de posición mientras se generan
- **Selección múltiple** con Ctrl+click / Shift+click, más un botón **Seleccionar todo** para todo lo del filtro actual (unificado entre pestañas); copia, eliminación y exportación por lotes
- **Clic derecho en cualquier tarjeta** para abrir su menú contextual (las acciones dependen del tipo)

### Barra de búsqueda y encabezado
- Un encabezado compacto de botones de icono con la línea de estado a la altura de la barra de búsqueda
- La búsqueda de imágenes ofrece chips **Nombre / OCR / Exacto** más un botón **Actualizar índice** con progreso
- El menú **Más** de la barra de título contiene un submenú **Ayuda** → *Wiki: Galería...*, sitio web, comprobación de actualizaciones, Acerca de

---

## Vídeos y GIFs

Las grabaciones son ciudadanos de primera clase en la Galería; la página antigua simplemente se olvidó de ellas.

- El estado vacío dice *«Todavía no hay vídeos ni GIFs — las grabaciones y las capturas GIF aparecerán aquí.»*
- El **clic por defecto** en un vídeo/GIF lo abre en el **Recortador de vídeo y GIF** (configurable mediante el mismo ajuste de acción al hacer clic que las imágenes)
- Extras del menú de la tarjeta para grabaciones:
  - **Recortador de vídeo y GIF** — volver a abrir el Recortador para ese archivo
  - **Copiar** — *«Vídeo copiado al portapapeles» / «GIF copiado al portapapeles»*
  - **Abrir** — reproducir con la app predeterminada del sistema
  - **Mostrar en la carpeta**, **Eliminar** como siempre

Consulta [Grabación de pantalla](Screen-Recording) para la captura y el recorte.

---

## Búsqueda

### Búsqueda de texto completo
El índice de búsqueda de imágenes cubre:
- Texto extraído con OCR
- Nombres de archivo

### Opciones de filtro
| Filtro | Descripción |
|---|---|
| **Categoría** | Todo, Imágenes, Vídeos y GIFs, Texto, Colores, Códigos |
| **Fuentes de búsqueda** | Nombres de archivo y texto de OCR, con un interruptor opcional de coincidencia exacta |
| **Resultados de búsqueda** | Solo las capturas coincidentes; la línea de estado muestra los recuentos de coincidencias y de tamaño |

La retención (1 día / 7 días / 30 días / 3 meses) y los límites de número de capturas se configuran en Configuración → Galería, no como filtros de la Galería.

---

## Acciones sobre las capturas

### Acción al hacer clic
Configura qué ocurre cuando haces clic en una captura de la Galería (Configuración → Galería):

| Acción | Descripción |
|---|---|
| **Abrir en el editor** | Abrir el editor de anotaciones (imágenes) / el Recortador (vídeos y GIFs) |
| **Copiar al portapapeles** | Copiar la imagen, el vídeo o el GIF. Una imagen también se puede pegar como archivo en el Explorador |
| **Abrir en el visor predeterminado** | Abrir con tu visor de imágenes / reproductor de vídeo |
| **Abrir la carpeta contenedora** | Mostrar el archivo en el Explorador |
| **Subir** | Compartir mediante el proveedor configurado |
| **Eliminar** | Quitar del historial y del disco |

### Menú contextual de la tarjeta (selección)
Además de la acción al hacer clic, el clic derecho ofrece: **Abrir**, **Abrir en el editor** (imágenes), **Compartir con…** (proveedores de subida), **Abrir con…** (Word / PowerPoint / Excel cuando están instalados, más un selector del sistema), **Extraer texto** (ejecutar OCR sobre una imagen), **Ver texto extraído** (tarjetas de OCR), **Copiar**, **Mostrar en la carpeta**, **Eliminar**.

### Acciones por lotes
- Selecciona varias capturas (Ctrl+click, Shift+click)
- Copia, elimina o exporta varios elementos a la vez

---

## Retención del historial

Configura la retención en **Configuración → Galería** (la retención solo está ahí; la ventana de la Galería no tiene controles de purga):

| Opción | Descripción |
|---|---|
| **Eliminar automáticamente capturas antiguas** | Nunca (predeterminado) / 1 día / 7 días / 30 días / 3 meses |
| **Limitar capturas** | Sin límite (predeterminado), o conservar solo las 50 / 100 / 250 / 500 / 1000 más recientes |
| **Eliminar archivos originales** | Eliminar también del disco los archivos de capturas y grabaciones al purgar (desactivado = los elementos purgados solo se ocultan de la Galería y los archivos se conservan) |

---

## Almacenamiento de datos

Todos los datos de la galería se almacenan localmente (siempre en AppData móvil: no hay distribución portable):
- **Almacén:** `%APPDATA%\CyberSnap\gallery\gallery.db` (SQLite, con cachés de miniaturas en `cache\`)
- **Imágenes/grabaciones:** la carpeta de capturas configurada (`%USERPROFILE%\Pictures\CyberSnap\`, con las subcarpetas `Videos\` / `GIFs\`)
- **Índice de búsqueda:** índice de texto completo para consultas rápidas

Los índices JSON heredados (`index.json`, `ocr_index.json`, `color_index.json`) son solo fuentes de migración, no el almacén activo.

No se envían datos a servidores externos salvo que subas una captura explícitamente. Detalles: [Archivos de configuración](Configuration-Files).
