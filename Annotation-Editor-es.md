[English](Annotation-Editor) · **Español**

# Editor de anotaciones

El Editor de anotaciones es un editor de imágenes completo que se abre después de cada captura (configurable) o puede iniciarse de forma independiente. Ofrece 17 herramientas de dibujo, formato de texto, gestión de color, deshacer/rehacer y múltiples formatos de exportación.

---

## Descripción general

El editor es una ventana sin bordes con marco personalizado que aloja un control de lienzo con una barra de herramientas a la izquierda y una barra de estado en la parte inferior.

![Editor de anotaciones de CyberSnap con una barra de herramientas a la izquierda y un lienzo con un cuadro, una flecha, un resaltado y pasos numerados.](https://cybergems.org/screenshots/cybersnap/editor-es.webp)

*Ejemplo de cómo combinar figuras, resaltados y pasos numerados en una misma captura (CyberSnap 1.25.1).*

**Apertura del editor:**
- Automáticamente después de cada captura (configurable)
- Mediante un atajo (configurable)
- Desde la Galería (elige **Abrir en el editor** como acción al hacer clic en la miniatura, o haz clic derecho en una captura y elige **Abrir en el editor**)
- Desde la Vista previa (haz clic en Editar)
- Línea de comandos: `CyberSnap.exe --editor`

### Instancia única
Solo puede haber una ventana del editor abierta a la vez. Las capturas nuevas, los archivos y los lienzos en blanco se abren como **pestañas** en esa ventana (consulta Editor multipestaña más abajo); al cerrar una pestaña con cambios sin guardar se pregunta si quieres guardar.

---

## Editor multipestaña

### Descripción general
El editor admite varios documentos en pestañas dentro de la misma ventana. Abre varias capturas o proyectos a la vez y cambia entre ellos al instante.

### Apertura de pestañas
- **Nueva captura** — Cuando el documento activo está en blanco, lo sustituye. Si no, se abre en una pestaña nueva.
- **Abrir archivo** — Se abre en una pestaña nueva si ya hay un documento activo.
- **Lienzo en blanco** — Crea un documento nuevo en blanco en una pestaña.
- **Archivos de proyecto** — Abre los proyectos .csnp en pestañas independientes.

### Barra de pestañas
- Aparece automáticamente cuando hay más de un documento abierto.
- Se ubica en la fila de la regla horizontal para ahorrar espacio vertical.
- Muestra el nombre del documento (o «Sin título» para los documentos sin guardar).
- **Indicador de cambios sin guardar** — Aparece un punto de color en las pestañas con cambios sin guardar.
- **Botón de cierre** — Cada pestaña tiene un botón de cierre (×).
- **Desplazamiento** — La rueda del mouse recorre las pestañas cuando hay muchas abiertas.

### Límite de pestañas
- **Límite flexible:** 8 pestañas. Aparece una advertencia al superar este límite.
- Al cerrar pestañas por encima del límite se vuelve al funcionamiento normal.

### Navegación entre pestañas
| Acción | Descripción |
|---|---|
| **Clic en la pestaña** | Cambia a ese documento |
| **Botón de cierre** | Cierra la pestaña (pregunta si quieres guardar si hay cambios sin guardar) |
| **Rueda del mouse** | Desplaza la barra de pestañas cuando hay muchas abiertas |
| **Ctrl + W** | Cierra el documento activo |

### Comportamiento
- **Un solo documento** — La barra de pestañas se oculta; solo se ve el lienzo.
- **Varios documentos** — La barra de pestañas aparece sobre el lienzo.
- **Restauración de la sesión** — Se recuerdan las pestañas abiertas entre sesiones.
- **Aviso para guardar** — Al cerrar una pestaña con cambios sin guardar se pregunta si quieres guardar los cambios.
- **Doble clic en el espacio vacío de la barra de pestañas** — Inicia un lienzo nuevo en blanco.

### Menús contextuales de las pestañas
Haz clic derecho en cualquier pestaña del editor (o en la barra de pestañas) para:

| Elemento | Descripción |
|---|---|
| **Cerrar / Cerrar documento (Ctrl+W)** | Cierra esa pestaña (pregunta si hay cambios sin guardar) |
| **Cerrar todas** | Cierra todas las pestañas |
| **Reabrir última cerrada** | Restaura el documento cerrado más recientemente |
| **Copiar ubicación / Copiar nombre completo** | Copia la carpeta guardada / la ruta completa (solo documentos guardados) |
| **Abrir en carpeta** | Muestra el archivo guardado en el Explorador |

---

## Herramientas de dibujo

### Herramientas de navegación
| Herramienta | Descripción |
|---|---|
| **Desplazar** | Arrastra para desplazar el lienzo. También establece el color/trazo activo para la siguiente forma. Las capturas nuevas se abren en Desplazar; las aperturas manuales con `--editor` permanecen en Seleccionar |
| **Mover (Seleccionar)** | Selecciona, mueve y redimensiona anotaciones. También establece el color/trazo activo |
| **Borrador** | Haz clic en las anotaciones para eliminarlas |

### Herramientas de dibujo
| Herramienta | Descripción | Restricciones |
|---|---|---|
| **Dibujar** | Trazo a mano alzada | — |
| **Rectángulo** | Dibuja rectángulos y cuadrados | Shift = cuadrado |
| **Círculo** | Dibuja elipses y círculos | Shift = círculo |
| **Línea** | Dibuja líneas rectas | Shift = ajuste a 45° |
| **Flecha** | Dibuja flechas con punta | Shift = ajuste a 45° |
| **Flecha curva** | Dibuja flechas con curva de Bézier | — |
| **Texto** | Añade anotaciones de texto con formato | — |
| **Resaltar** | Superposición de resaltado semitransparente | — |
| **Desenfocar** | Pixeliza/desenfoca regiones para proteger la privacidad | — |
| **Número de paso** | Insignias numeradas que se incrementan automáticamente | — |
| **Lupa** | Lente de aumento con zoom 3× | — |
| **Emojis** | Coloca glifos de emoji desde el selector | Desplázate para redimensionar |

### Herramientas de transformación
| Herramienta | Descripción |
|---|---|
| **Cortar franja** | Elimina franjas horizontales o verticales |
| **Recortar** | Recorta a una región rectangular |
| **Girar 90° a la derecha** | Gira el lienzo en sentido horario |
| **Girar 90° a la izquierda** | Gira el lienzo en sentido antihorario |
| **Voltear vertical** | Voltea el lienzo verticalmente |
| **Voltear horizontal** | Voltea el lienzo horizontalmente |

---

## Restricciones y modificadores de las herramientas

| Modificador | Efecto |
|---|---|
| **Shift (mantener pulsado)** | Restringe las proporciones (cuadrado/círculo), ajusta los ángulos (45°) |
| **Space (mantener pulsado)** | Desplazamiento temporal desde cualquier herramienta |
| **Enter** | Confirma la operación de Recortar/Cortar franja |
| **Escape** | Cancela la operación actual, deselecciona la herramienta |
| **Rueda del mouse** | Ajusta el tamaño (Emojis) o el zoom |

---

## Sistema de color

### Paleta predefinida
11 colores predefinidos:
- Cian, Azul, Morado, Rojo, Naranja, Amarillo, Verde, Blanco, Rosa, Gris, Negro

### Color personalizado
- El botón 12 abre el **Selector de color desplegable**
- Guarda el color personalizado en la configuración
- Clic sin color personalizado → abre el selector
- Clic con color personalizado → lo aplica directamente

### Muestra de color junto al cursor
Una ficha flotante junto al cursor muestra el color y el grosor de trazo de la herramienta actual. Visible para: Dibujar, Flecha, Flecha curva, Línea, Rectángulo, Círculo, Resaltar.

---

## Grosor del trazo

### Grosores predefinidos
5 grosores de trazo: **2, 3, 4, 6, 10** puntos

### Escalado proporcional
Las anotaciones se escalan proporcionalmente con el tamaño del lienzo respecto a un ancho estándar de 1280px. Las imágenes más grandes usan trazos más gruesos automáticamente para mantener la coherencia visual.

---

## Herramienta de texto

### Barra de formato flotante
Aparece una barra de herramientas sobre el texto que se está editando con:

| Botón | Función |
|---|---|
| **B** | Alterna negrita |
| **I** | Alterna cursiva |
| **Contorno** | Alterna el contorno del texto |
| **Sombra** | Alterna la sombra paralela |
| **Fondo** | Alterna la ficha de fondo |
| **Fuente** | Menú desplegable de familia de fuentes |
| **−** | Reduce el tamaño de fuente |
| **+** | Aumenta el tamaño de fuente |
| **Tirador** | Arrastra para mover el cuadro de texto |
| **Alinear a la izquierda** | Alineación izquierda |
| **Centrar** | Alineación centrada |
| **Alinear a la derecha** | Alineación derecha |

### Menú desplegable de fuentes
- Fuentes del sistema + favoritas + recientes
- 12 elementos visibles, con desplazamiento
- Columna de estrella para marcar favoritos
- Guarda las fuentes recientes y favoritas en la configuración

### Edición de texto en línea
- Cuadro de texto multilínea con `AcceptsReturn`
- **Enter** confirma el texto; **Shift+Enter** inserta un salto de línea
- **Escape** cancela la edición
- Doble clic para seleccionar una palabra
- Los tiradores de las esquinas redimensionan el tamaño de fuente mientras se arrastra
- La rueda del mouse ajusta el tamaño de fuente durante la edición

### Persistencia del estilo de texto
La configuración del estilo de texto se conserva entre anotaciones:
- Negrita (predeterminado: true), Cursiva (predeterminado: false)
- Contorno (predeterminado: true), Sombra (predeterminado: true)
- Fondo (predeterminado: false)
- Tamaño de fuente (predeterminado: 24), Familia de fuente (predeterminado: Segoe UI)
- Rango de tamaño de fuente: 10–120

---

## Sistema de selección

### Herramienta Mover
- Haz clic en una anotación para seleccionarla (según su superficie, no el interior hueco)
- Arrastra para mover la anotación seleccionada
- 8 tiradores de redimensionado: 4 esquinas + 4 bordes
- Perilla central para los elementos que solo se pueden mover

### Rotación de formas
Las formas seleccionadas muestran un **tirador de rotación** (flecha circular) sobre el cuadro delimitador:
- Arrastra para girar la forma libremente
- **Shift** ajusta la rotación a incrementos de 15°
- El cursor de rotación aparece al pasar el mouse sobre el tirador

### Selección automática
- Las **formas nuevas** se seleccionan automáticamente después de dibujarlas
- **Deshacer/Rehacer** restaura el estado de selección anterior

### Selección por rectángulo elástico
Haz clic y arrastra sobre el espacio vacío para seleccionar con un rectángulo elástico.

### Selección múltiple
- **Ctrl+Click** alterna elementos en la selección múltiple
- Arrastrar en grupo mueve todos los elementos seleccionados
- Un banner fijo muestra el recuento: «{N} objetos seleccionados»

### Seleccionar todo
- **Ctrl+A** selecciona todas las anotaciones
- Doble clic en modo Seleccionar selecciona todo

---

## Herramienta Desenfocar

Desenfoque basado en pixelación para ocultar información sensible:
- Reduce la región a bloques (10px) y luego la amplía con interpolación bilineal
- Se renderiza sobre el mapa de bits base limpio (ignora las demás anotaciones)
- Usa un búfer auxiliar por rendimiento

---

## Herramienta Número de paso

Insignias numeradas que se incrementan automáticamente:
- Número siguiente = número existente máximo + 1
- Insignia circular con sombra, borde interior y texto con contraste
- Vista fantasma (60% de opacidad) sigue al cursor antes de colocarla

---

## Herramienta Lupa

Lente de aumento que muestra el detalle ampliado:
- Factor de zoom **3×**
- Se muestrea una **región de origen de 50px**
- Lente circular con interpolación de vecino más cercano (píxeles nítidos)
- Retícula en el centro
- Posicionamiento automático: pasa al lado opuesto si está cerca del borde de la imagen
- Vista fantasma al 65% de opacidad durante el hover

---

## Herramienta Emojis

### Ventana emergente del selector de emojis
- El cuadro de búsqueda filtra el catálogo de emojis por nombre
- Cuadrícula dibujada por el propietario (8 columnas × N filas, celdas de 40px)
- Desplazable con la rueda del mouse
- Teclado: Escape cierra, Space inicia el desplazamiento
- Ventana emergente de 360×384px, situada junto al botón de la herramienta

### Colocación de emojis
- La rueda del mouse ajusta el tamaño (rango de 16–128px); `[` `]` también redimensionan
- Vista fantasma al 60% de opacidad sigue al cursor
- Se coloca en la posición del clic con el tamaño de mapa de bits escalado
- Recuerda el último glifo: al volver a seleccionar Emojis lo restaura y reabre el cajón; haz clic en el lienzo para estamparlo y cerrar, o pulsa de nuevo el botón de la herramienta para guardar el selector

---

## Guía rápida

El botón `?` de la barra de herramientas (y el menú **Más** de la barra de título → submenú **Ayuda** → *Wiki: Editor de anotaciones...*) abre una burbuja de tutorial:

- Diseño renovado con iconos legibles; se cierra cuando el editor pierde el foco, con `Esc`, o al elegir una ficha de acción
- Las herramientas de dibujo siempre preparan un color de paleta (cian por defecto) para que la primera forma nunca sea un trazo de solo sombra
- Los banners de acción se desvanecen/deslizan más rápido y se descartan al pasar el mouse; girar/voltear muestran sus propios banners

---

## Herramienta Recortar

### Interacción
- 8 tiradores de recorte: 4 esquinas (en forma de L) + 4 puntos medios de los bordes (en forma de píldora)
- Superposición oscura fuera de la región de recorte
- Borde cian discontinuo alrededor del área de recorte
- Arrastra desde el espacio vacío para crear un nuevo rectángulo de recorte

### Confirmación
- La tecla **Enter** confirma el recorte
- **Doble clic** dentro del recorte lo confirma
- Salir de la herramienta Recortar lo confirma
- **Escape** o **clic derecho** cancela

---

## Herramienta Cortar franja

Elimina franjas horizontales o verticales de la imagen:
- Detección automática del eje según la dirección del arrastre
- **Shift** bloquea el eje
- Superposición oscura sobre la franja que se va a eliminar
- Borde cian e insignia de tamaño
- Se confirma/abandona como Recortar
- Accesible desde la paleta del editor (herramientas de transformación)

---

## Redimensionar el lienzo

### Tiradores de redimensionado
8 tiradores cian flotando fuera del borde de la imagen:
- **Tiradores de borde** (4): extienden/recortan el lienzo en una dirección
- **Tiradores de esquina** (4): redimensionan el lienzo en dos direcciones a la vez
- **Predeterminado:** extender/recortar el lienzo (ancla en el borde opuesto)
- `ResizeHandlesScaleContent`: escala el contenido en su lugar
- **Shift** en una esquina: alterna conservar/romper la proporción

### Interacción
- Diálogo de confirmación antes de aplicar
- Insignia de tamaño en vivo muestra las dimensiones durante el arrastre

### Límites
| Límite | Valor |
|---|---|
| **Mínimo** | 16 × 16 px |
| **Máximo** | 32768 × 32768 px |

---

## Operaciones de transformación

### Rotación
| Operación | Descripción |
|---|---|
| **Girar 90° a la derecha** | Gira el lienzo en sentido horario |
| **Girar 90° a la izquierda** | Gira el lienzo en sentido antihorario |
| **Girar 180°** | Voltea ambos ejes |

### Voltear
| Operación | Descripción |
|---|---|
| **Voltear horizontal** | Reflejo de izquierda a derecha |
| **Voltear vertical** | Reflejo de arriba abajo |

> ⚠️ Las transformaciones aplanan las anotaciones en el mapa de bits (con diálogo de confirmación).

---

## Zoom y desplazamiento

### Controles de zoom
| Control | Acción |
|---|---|
| **Acercar** | Aumenta el zoom 1.15× por clic |
| **Alejar** | Reduce el zoom 1.15× por clic |
| **Ajustar a ventana** | Escala automáticamente para ajustar a la ventana |
| **Tamaño real** | Correspondencia de píxeles 1:1 (100%) |
| **Porcentaje de zoom** | Clic para recorrer los preajustes |

### Rango de zoom
- **Mínimo:** 10%
- **Máximo:** 800%
- **Paso:** 1.15× por clic o muesca de la rueda del mouse

### Atajos de teclado
| Atajo | Acción |
|---|---|
| **Ctrl + Plus** | Acercar |
| **Ctrl + Minus** | Alejar |
| **Ctrl + 0** | Ajustar a ventana |
| **Ctrl + 1** | Tamaño real |
| **Rueda del mouse** | Acercar/alejar |
| **Space + arrastrar** | Desplazamiento temporal |

### Desplazamiento
- Haz clic y arrastra con la herramienta Desplazar para mover el lienzo
- Aparecen barras de desplazamiento cuando el contenido supera la ventana

---

## Deshacer/Rehacer

### Arquitectura
- Patrón de comando con `IEditCommand` (`Apply()`/`Revert()`)
- Dos pilas: deshacer y rehacer
- Límite de historial configurable (1–200 pasos, predeterminado 100)
- Máximo 200 anotaciones por lienzo

### Tipos de comando
| Comando | Descripción |
|---|---|
| `AddAnnotationCommand` | Añade una anotación nueva |
| `DeleteAnnotationCommand` | Elimina una anotación |
| `ReplaceAnnotationCommand` | Reemplaza una anotación |
| `TransformAnnotationCommand` | Mueve/redimensiona una anotación |
| `TransformMultipleAnnotationsCommand` | Mueve/redimensiona varias |
| `DeleteMultipleAnnotationsCommand` | Elimina varias |
| `AddMultipleAnnotationsCommand` | Añade varias |
| `CropCommand` | Recorta el lienzo |
| `CutOutCommand` | Corta franjas |
| `ResizeCanvasCommand` | Redimensiona el lienzo |
| `TransformCanvasCommand` | Gira/voltea el lienzo |
| `PasteImageCommand` | Pega una imagen |
| `EraseCommand` | Herramienta Borrador |

### Atajos de teclado
| Atajo | Acción |
|---|---|
| **Ctrl + Z** | Deshacer |
| **Ctrl + Y** | Rehacer |
| **Ctrl + Shift + Z** | Rehacer (alternativo) |

---

## Exportar y guardar

### Formato de proyecto (.csnp)
Guarda el proyecto editable completo:
- Mapa de bits base + todas las anotaciones + guías
- Conserva la editabilidad de todos los elementos vectoriales
- Ábrelo y sigue editando más adelante

### Exportación de imagen
| Formato | Extensión | Descripción |
|---|---|---|
| **PNG** | `.png` | Compresión sin pérdida, mejor calidad |
| **JPEG** | `.jpg` | Calidad ajustable, archivos más pequeños |
| **PDF** | `.pdf` | Exportación de documento con opciones de página |

### Opciones de exportación a PDF
| Opción | Opciones |
|---|---|
| **Tamaño de página** | Ajustar, A4, Legal, A3, Carta |
| **Orientación** | Vertical, Horizontal |
| **Márgenes** | Configurables (cm) |
| **Disposición de la imagen** | Ajustar a página, dibujo 1:1 |
| **Modo de extensión** | Imágenes altas divididas en varias páginas |
| **Metadatos** | Título, Autor, Etiquetas |

### Copiar al portapapeles
**Copiar imagen** genera la imagen del lienzo actual, incluidos los cambios sin guardar. Pégala como imagen en otra aplicación o como archivo en el Explorador.

---

## Menú contextual

### Clic derecho en el lienzo
| Elemento del menú | Acción |
|---|---|
| **Abrir imagen...** | Abre un archivo de imagen |
| **Pegar** | Pega desde el portapapeles |
| **Guardar proyecto...** | Guarda el proyecto .csnp |
| **Redimensionar lienzo...** | Abre el diálogo de redimensionado |
| **Transformar** → Girar 90° a la derecha/izquierda, 180°, Voltear horizontal/vertical | Transformaciones del lienzo |
| **Ajustar a ventana** | Zoom para ajustar |
| **Restablecer zoom** | Vuelve al 100% |
| **Deshacer / Rehacer** | Operaciones del historial |
| **Salir** | Cierra el editor |

### Deseleccionar herramienta
El clic derecho en el lienzo deselecciona la herramienta actual y vuelve a Mover, mostrando el banner «Herramienta deseleccionada».

---

## Barra de estado

### Lado izquierdo
- Área de sugerencias con icono de bombilla
- Texto dinámico según la herramienta/estado actual
- Se oculta cuando el ancho de la ventana es < 950px

### Lado derecho
- **Visualización de coordenadas** — X, Y en el espacio de la imagen
- **Controles de zoom** — Deslizador (10–800%), etiqueta de porcentaje, restablecer, ajustar
- **Interruptores** — Autoajuste al cargar, bloqueo del modo de desplazamiento

---

## Barra superior

### Barra de título
- Área de marca: icono del Editor + título «CyberSnap»
- Visualización del nombre de archivo con indicador LED de estado:
  - **Ámbar** — Cambios sin guardar
  - **Azul** — Lienzo nuevo (sin título)
  - **Verde** — Guardado
- Controles de ventana: Cerrar, Maximizar/Restaurar, Minimizar
- Menú Más (empieza con Donar)

### Barra de comandos
- **Deshacer** / **Rehacer**
- **Galería** — Abre la ventana del historial
- **Captura** — Toma una captura nueva
- **Nuevo** / **Abrir** / **Guardar**
- **Copiar** / **Pegar**
- **Exportar** botón dividido — Principal + menú con chevron (PNG/JPEG/PDF)
- **Compartir** botón dividido — Principal + chevron (proveedores)

---

## Superposición de bienvenida

Cuando el editor se abre con un lienzo en blanco:
- Tarjeta centrada con sombra paralela de varias capas
- Icono: marco de foto con dibujo de montaña, insignia de destello
- Título: «Suelta una imagen o un proyecto»
- Sugerencia: «Doble clic · arrastrar y soltar»
- 5 fichas de acción: **Nuevo lienzo**, **Abrir**, **Pegar**, **Captura**, **Guía rápida**
- Estado al arrastrar encima con borde resaltado

---

## Líneas de guía

- Líneas cian discontinuas horizontales y verticales con sombra
- Resaltado al pasar el mouse (más brillantes y gruesas)
- Arrastra desde las reglas para crearlas
- Elimínalas arrastrándolas fuera del lienzo
- Controladas por el ajuste `EditorShowRulers`

---

## Atajos de teclado

### Operaciones de archivo
| Atajo | Acción |
|---|---|
| **Ctrl + N** | Lienzo nuevo |
| **Ctrl + O** | Abrir archivo |
| **Ctrl + S** | Guardar proyecto |
| **Ctrl + Shift + S** | Guardar como... |
| **Ctrl + Shift + U** | Compartir/subir |
| **Ctrl + W** | Cerrar documento / pestaña |

### Operaciones de edición
| Atajo | Acción |
|---|---|
| **Ctrl + C** | Copiar al portapapeles |
| **Ctrl + V** | Pegar imagen |
| **Ctrl + A** | Seleccionar todo |
| **Ctrl + D** | Duplicar selección |
| **Delete** | Eliminar seleccionados |
| **Escape** | Deseleccionar herramienta / cancelar |

### Operaciones de vista
| Atajo | Acción |
|---|---|
| **Ctrl + Plus** | Acercar |
| **Ctrl + Minus** | Alejar |
| **Ctrl + 0** | Ajustar a ventana |
| **Ctrl + 1** | Tamaño real |
| **Rueda del mouse** | Acercar/alejar |

### Transformación
| Atajo | Acción |
|---|---|
| **Ctrl + Z** | Deshacer |
| **Ctrl + Y** | Rehacer |
| **Ctrl + Shift + Z** | Rehacer (alternativo) |

### Todas las herramientas tienen atajos configurables.

---

## Arrastrar y soltar

Arrastra archivos de imagen sobre cualquier parte del editor para abrirlos. Admite los mismos formatos que el diálogo Abrir.

---

## Referencia de ajustes

| Ajuste | Ubicación | Descripción |
|---|---|---|
| **Apertura automática tras la captura** | Configuración → Captura | Inicia el editor automáticamente |
| **Ajustar a ventana al abrir** | Configuración → Editor | Ajusta el zoom al lienzo automáticamente |
| **Mostrar reglas** | Configuración → Editor | Muestra las reglas del lienzo |
| **Mostrar coordenadas** | Configuración → Editor | Muestra la posición del cursor |
| **Mostrar sugerencias** | Configuración → Editor | Muestra tooltips contextuales |
| **Mostrar banners** | Configuración → Editor | Muestra banners de notificación |
| **Controles de recorte automático** | Configuración → Editor | Controles de recorte automático de la interfaz |
| **Mostrar controles de tamaño** | Configuración → Editor | Muestra los tiradores de redimensionado del lienzo |
| **Redimensionar escala el contenido** | Configuración → Editor | Escalar frente a extender al redimensionar |
| **Bloquear objetos en modo desplazamiento** | Configuración → Editor | Bloquea los objetos en el modo de desplazamiento |
| **Límite de deshacer** | Configuración → Editor | Profundidad del historial (1–200) |
| **Mostrar barras de desplazamiento** | Configuración → Editor | Superposiciones de barras de desplazamiento personalizadas |
| **Color de la herramienta** | Configuración → Editor | Color de anotación predeterminado |
| **Grosor del trazo** | Configuración → Editor | Grosor de trazo predeterminado |
| **Tamaño de fuente del texto** | Configuración → Editor | Tamaño de texto predeterminado |
