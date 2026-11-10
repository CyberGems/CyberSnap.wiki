[English](Notifications) · **Español**

# Notificaciones

CyberSnap usa notificaciones emergentes para mantenerte informado sobre eventos y acciones sin interrumpir tu flujo de trabajo. Las notificaciones aparecen como ventanas emergentes no intrusivas en tu pantalla.

Todas las opciones de notificaciones y sonidos están en **Configuración → pestaña Notificaciones** (comportamiento de las notificaciones) y **Configuración → pestaña Sonidos** (sonidos por evento).

---

## Tipos de notificación

### Notificaciones de captura
| Evento | Contenido | Acciones |
|---|---|---|
| **Captura correcta** | Vista previa en miniatura de la captura | Editar, Copiar, Compartir, Abrir |
| **Grabación completada** | Duración y tamaño del archivo | Abrir, Abrir carpeta, Recortar |
| **Subida completada** | Vista previa de la imagen subida y URL | Copiar URL, Abrir en el navegador |
| **Error al subir** | Mensaje de error y motivo | Reintentar, Ver ajustes |
| **OCR completado** | Vista previa del texto extraído | Copiar, Traducir, Buscar |
| **Progreso de la captura con desplazamiento** | Páginas capturadas y estado de unión | Cancelar, Vista previa |

### Notificaciones de sistema
| Evento | Contenido | Acciones |
|---|---|---|
| **Actualización disponible** | Número de la nueva versión con un vistazo a las notas de la versión | Abre la sección de actualización de Acerca de: Ver release, Omitir esta versión, Actualizar ahora |
| **Logro desbloqueado** | Nombre y descripción del logro (las celebraciones se encolan para aparecer después de la notificación actual en lugar de reemplazarla) | Ver logros |
| **Conflicto de atajo** | Atajo en conflicto y aplicación | Resolver, Ignorar |
| **Límite de almacenamiento alcanzado** | Uso actual y límite | Abrir configuración, Borrar historial |

### Notificaciones de error
| Evento | Contenido | Acciones |
|---|---|---|
| **Error de captura** | Descripción del error | Reintentar, Informar |
| **Tiempo de espera de subida agotado** | Proveedor y duración | Reintentar, Cambiar ajustes |
| **Error de OCR** | Motivo del fallo | Reintentar, Cambiar idioma |
| **Error al guardar** | Ruta del archivo y error | Reintentar, Elegir ubicación |

---

## Ajustes de notificaciones (pestaña Notificaciones)

### General
| Ajuste | Descripción |
|---|---|
| **Activar notificaciones** | Interruptor maestro de todas las notificaciones (`NotificationsEnabled`) |
| **Notificaciones de sistema** | Subinterruptor para mensajes de estado breves de solo texto (solo se aplica cuando el interruptor maestro está activado) |
| **Celebraciones** | Muestra notificaciones festivas de logros |

### Ubicación
| Ajuste | Descripción |
|---|---|
| **Posición** | Esquina/borde de la pantalla: TopLeft, **TopCenter** (predeterminado), TopRight, BottomLeft, BottomCenter, BottomRight, Left, Right |
| **Monitor** | **Auto/Follow** (por defecto, `-1`) o un índice de monitor fijo |

El primer aviso ya respeta la posición configurada en el monitor elegido, incluso si Windows aplica una escala distinta en cada pantalla.

### Temporización
| Ajuste | Descripción |
|---|---|
| **Duración de la notificación de captura** | Cuánto tiempo permanecen visibles las notificaciones de captura (por defecto **2.5 s**) |
| **Duración de la notificación del sistema** | Cuánto tiempo permanecen visibles las notificaciones de sistema (por defecto **4.0 s**) |
| **Desvanecimiento** | Duración de la animación de desvanecimiento (por defecto **1.0 s**) |

### Comportamiento al hacer clic
| Ajuste | Opciones |
|---|---|
| **Acción al hacer clic en la vista previa** | Qué hace un clic izquierdo en el cuerpo de la vista previa de la notificación: Abrir en editor (por defecto), Abrir en visor predeterminado, Copiar al portapapeles, Guardar, Abrir en Galería, Cerrar |

---

## Botones de acción de las notificaciones

Las notificaciones muestran botones de acción contextuales según su tipo (notificaciones de captura: Guardar, Copiar, Editar, Compartir, Historial/Galería, Eliminar, Fijar en pantalla (Pin), Cerrar; notificaciones de sistema: un subconjunto).

> Nota: el antiguo **diseñador de botones** (preajustes Minimal / Standard / Full / None y posicionamiento por ranura de cada botón) se **eliminó de Configuración**; los restos siguen siendo operaciones vacías en el código (`SettingsWindow.Toast.cs`). Las notificaciones respetan el diseño guardado, pero actualmente no hay interfaz para cambiar los preajustes ni la posición de los botones.

---

## Notificación de actualización

La notificación de actualización es silenciosa, permanece en pantalla 14 s y nunca descarga nada por sí sola. Al hacer clic en ella se abre la sección de actualización de la ventana Acerca de con un vistazo a las notas de la versión y tres acciones:

- **Ver release** — abre la página de la release en GitHub
- **Omitir esta versión** silencia el aviso, la insignia del widget y el LED de la bandeja hasta que aparezca una versión más nueva.
- **Actualizar ahora** descarga el instalador con el progreso en pantalla y luego lo inicia.

La comprobación manual desde Acerca de siempre informa, y la descarga reactiva las notificaciones.

---

## Horario silencioso

El horario silencioso suprime las notificaciones que no son de error durante una franja horaria configurable. Los avisos de error siguen apareciendo.

### Cómo funciona
- Cuando el horario silencioso está activo, todas las notificaciones que no son de error se silencian
- Los avisos de error críticos siguen mostrándose con normalidad
- Las vistas previas de captura y los mensajes de estado permanecen en silencio
- Los botones de notificación de prueba omiten el horario silencioso

### Configuración
1. Ve a Configuración → pestaña Notificaciones
2. Activa **Horario silencioso**
3. Define la hora **Desde** (inicio de la franja silenciosa)
4. Define la hora **Hasta** (fin de la franja silenciosa)

### Horario
- Las horas se eligen en incrementos de 30 minutos (p. ej., 22:00, 22:30, 23:00)
- Admite **rangos que cruzan la medianoche** (p. ej., 22:00–07:00)
- Se basa en la hora local del sistema

### Valores predeterminados
| Ajuste | Valor predeterminado |
|---|---|
| **Inicio** | 22:00 |
| **Fin** | 07:00 |

### Visualización del estado
La página de ajustes muestra un estado dinámico:
- **"Activo ahora — solo alertas críticas hasta las {end}"** — cuando el horario silencioso está activo en ese momento
- **"Empieza a las {start}"** — cuando el horario silencioso está inactivo

### Omisión
Lo siguiente omite el horario silencioso:
- Notificaciones de error (siempre se muestran)
- Botones de notificación de prueba en los ajustes (para previsualizar el aspecto de las notificaciones)

---

## Sonidos (pestaña Sonidos)

Cada evento tiene su propia tarjeta con:

- **Interruptor de activación** — silencia o activa el sonido de ese evento (la tarjeta se atenúa cuando está silenciado)
- **Botón de reproducción** — previsualiza el sonido actual
- **Explorar** — elige un archivo de audio personalizado (`MP3`/`WAV`, por defecto `.mp3`); la tarjeta muestra entonces el nombre del archivo en lugar de *Predefinido*, y el nuevo sonido se reproduce al instante como confirmación
- **Restablecer** — descarta el archivo personalizado y vuelve al sonido *Predefinido*
- **Interruptor maestro** — "todos los sonidos activados"; si desactivas todos los eventos, se desactiva automáticamente
- **Restablecer todo** — borra todos los archivos personalizados y reactiva todos los sonidos

### Eventos con sonido
Inicio, Captura, Selector de color, Texto OCR, Escaneo QR / Código de barras, Inicio de grabación, Fin de grabación, Subida / Compartir, Logro, Notificación de sistema, Vista previa de captura, Error.

Los sonidos predefinidos se incluyen dentro de la app (`Assets/Sounds/`); los archivos personalizados se referencian por ruta en los ajustes: no hay una carpeta de sonidos con nombre fijo donde soltar archivos.
