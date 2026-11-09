[English](Capture) · **Español**

# Captura

CyberSnap ofrece varios métodos de captura para cualquier situación. Todos los modos de captura son accesibles mediante atajos, el Widget de captura flotante o el menú contextual de la bandeja del sistema.

---

## Modos de captura

### Captura de área
Selecciona una región rectangular en pantalla para capturarla. La superposición de región ofrece:
- **Guías de cruz** — Líneas de alineación de precisión que siguen a tu cursor
- **Lupa de captura** — Vista ampliada de píxeles para una selección precisa
- **Indicador de dimensiones** — Ancho/alto en tiempo real del área seleccionada
- **Detección inteligente de ventanas** — Resalta automáticamente las ventanas bajo el cursor

**Cómo usar:**
1. Inicia la captura de área (mediante atajo o widget)
2. Haz clic y arrastra para seleccionar la región
3. Suelta para entrar en la confirmación, ajusta la selección o anota y luego confirma (cuando la confirmación de captura está activada).

### Captura de ventana activa
Captura automáticamente la ventana que tiene el foco. CyberSnap detecta los bordes de la ventana con precisión, incluidas las esquinas redondeadas y las sombras (configurable).

### Captura de pantalla completa
Captura todo el escritorio virtual (todos los monitores en una configuración de varios monitores).

### Captura con desplazamiento
Desplaza automáticamente una ventana o página y cose varias capturas en una sola imagen alta. El motor se optimizó para ganar velocidad con una entrega directa a la vista previa. Ideal para:
- Páginas web largas
- Documentos
- Conversaciones de chat
- Archivos de código

**Cómo usar:**
1. Inicia la captura con desplazamiento
2. Selecciona la región a capturar
3. CyberSnap desplaza y cose el contenido automáticamente
4. Usa la vista previa para confirmar o ajustar manualmente el solapamiento

### Barra de captura con desplazamiento
- **Modo automático** (predeterminado) desplaza y cose sin intervención; el **modo manual** se desplaza con la rueda y captura cada fotograma con `Space`
- Leyenda del modo, estado en vivo, píldoras de Iniciar/Detener y un botón de ayuda con una guía de uso más consejos de control que aparecen con retardo
- La barra se ajusta a su contenido, conserva su posición de arrastre y las selecciones se limitan al monitor inicial en configuraciones de varios monitores

### Repetir última área
Vuelve a capturar exactamente la misma región que tu captura anterior. Útil para:
- Supervisar cambios a lo largo del tiempo
- Capturar estados secuenciales
- Comparar capturas de antes y después

---

## Widget de captura

El **Widget de captura** es un botón flotante siempre disponible en tu pantalla que ofrece acceso con un clic a todos los modos de captura.

### Funciones
- **Acoplable** — Se acopla a cualquier borde de la pantalla
- **Mosaico principal de captura**: un área clicable más grande con una superficie al pasar el mouse como la de la bandeja del sistema y más espacio por encima y por debajo de la marca de captura.
- **Siempre visible** — Permanece visible sobre otras ventanas
- **Activación al pasar el mouse** — Muestra el menú completo al pasar el mouse (retardo configurable)
- **Compatibilidad con varios monitores**: elige **Seguir monitor activo** (predeterminado), **Seguir cursor** o una pantalla fija. Seguir cursor cambia de pantalla cuando el puntero pasa a otro monitor, sin un clic adicional ni un cambio de foco de teclado. El seguimiento se pausa mientras usas el panel, abres sus menús o arrastras el widget. La elección se recuerda y se sincroniza con Configuración; la posición conserva el borde y el desplazamiento seleccionados al DPI de cada pantalla.
- **Apariencia personalizable** — Ajusta el tamaño y la posición en la configuración
- **Cuadrícula de acciones 3×3**: Captura con desplazamiento / MP4 / GIF, OCR / Selector de color / QR, Regla / Zoom / Fijar en pantalla (Pin), con un separador entre las acciones de captura y las herramientas. Los tooltips de dos líneas explican cada acción y permanecen por encima del widget.
- **Menú Más agrupado**: configura por modo la entrega al portapapeles y a la ventana de resultados, con interruptores de cursor independientes para imagen/MP4/GIF, vista previa de captura con desplazamiento y preferencias del Recortador para MP4/GIF. El menú se mantiene sincronizado con Configuración y con las herramientas abiertas.

### Configuración
- Mostrar/ocultar el widget
- Elegir el borde de acople (arriba, abajo, izquierda, derecha)
- Elegir el monitor de destino
- Ajustar el retardo al pasar el mouse

---

## Barra de captura y Zoom

La barra de captura incluye OCR, Selector de color, QR, Regla, Zoom y Fijar en pantalla (Pin). Los tooltips muestran una breve explicación y el atajo global configurado de la herramienta, si tiene uno. No hay un conjunto aparte de atajos de lanzamiento O/C/Q/R. Al pasar el mouse sobre los botones de modo de captura/grabación se abren sus menús desplegables.

`Tab` / `Shift+Tab` recorre los botones visibles de la barra de captura; `Space` activa el botón enfocado, mientras que `Enter` confirma la captura. Los controles de anotación y confirmación conservan sus funciones habituales.

Para capturas ampliadas, inicia [Zoom](Standalone-Tools#zoom), encuadra la vista desplazándote con el mouse y usando el zoom de la rueda, y luego pulsa `C` para una región o `Enter` para la vista completa. A continuación viene la etapa normal de confirmación y anotación. Cancelar vuelve a la misma vista de Zoom; al completar se siguen tus preferencias habituales de captura, incluida la Vista previa opcional.

La acción [Fijar en pantalla (Pin)](Standalone-Tools#pin-to-screen) de la barra de captura reutiliza la pantalla congelada y te permite seleccionar, ajustar y anotar una región antes de abrirla como referencia flotante.

---

## Herramientas de precisión

### Guías de cruz
Líneas horizontales y verticales que se extienden por toda la pantalla desde la posición de tu cursor, y te ayudan a alinear las capturas con los elementos de la pantalla.

### Lupa de captura
Una vista ampliada alrededor de tu cursor que muestra los píxeles individuales. La lupa muestra:
- Nivel de zoom (configurable)
- Código de color en la posición del cursor (HEX/RGB)
- Coordenadas de píxel

### Detección de ventanas
Detecta y resalta automáticamente ventanas, controles y elementos de la interfaz bajo tu cursor para capturar con precisión una ventana o un elemento.

---

## Guía rápida

En la primera captura de área, una guía en forma de globo de diálogo anclada al logo de la barra de captura explica lo básico:

- Se muestra automáticamente una vez (se recuerda mediante `HasSeenQuickStartGuide`); haz clic en el logo de la barra de captura en cualquier momento para volver a abrirla
- Se cierra con `Esc`, al iniciar un arrastre, al cambiar de herramienta o al hacer clic fuera
- El widget de captura y el editor de anotaciones tienen cada uno su propio globo equivalente (el globo del editor también se cierra cuando el foco sale del editor)

Durante la confirmación, haz clic en el logo de la barra de anotaciones o en Más → **Anotar y confirmar** para ver ayuda contextual de capturas, Fijar en pantalla (Pin) o Zoom. Las instrucciones siguen la etapa actual y la visibilidad de la barra de anotaciones. Fijar en pantalla (Pin) y Zoom mantienen la barra oculta durante la selección inicial de la región; los controles normales de ajuste y anotación vuelven en la confirmación. El indicador de dimensiones se puede arrastrar lejos del contenido de la imagen.

El menú del widget de captura, las superposiciones de escaneo OCR/códigos de barras (con una animación de línea de escaneo) y todos los menús de la barra de título incluyen también un submenú **Ayuda** que enlaza directamente con la página de la wiki correspondiente.

---

## Después de la captura

Cuando termina una captura, CyberSnap puede mostrar un cuadro de diálogo de [Vista previa](Capture-Preview) con zoom, acciones, pestañas y cuenta atrás de cierre automático. Las capturas nuevas se apilan como pestañas en la vista previa abierta en lugar de reemplazarla. Consulta la página de [Vista previa](Capture-Preview) para ver todos los detalles.

También puedes configurar acciones inmediatas:

| Acción | Descripción |
|---|---|
| **Copiar al portapapeles** | Coloca la imagen en el portapapeles del sistema |
| **Abrir en el editor** | Abre el editor de anotaciones con la captura |
| **Abrir en el visor predeterminado** | La abre con tu visor de imágenes predeterminado |
| **Compartir automáticamente** | La sube automáticamente a tu proveedor predeterminado |
| **Ninguna** | La guarda en silencio (o la descarta según la configuración) |

---

## Configuración de captura

| Ajuste | Descripción |
|---|---|
| **Modo de captura predeterminado** | Qué modo usar al iniciar una captura genérica |
| **Retardo de captura** | Tiempo de espera antes de la captura (0–10 segundos) |
| **Incluir cursor** | Si se incluye el cursor del mouse en las capturas |
| **Calidad JPEG** | Nivel de compresión para capturas JPEG (1–100) |
| **Lado largo máximo** | Redimensiona automáticamente las imágenes que superan esta dimensión |
| **Formato de imagen** | PNG, JPEG o BMP |
| **Guías de cruz** | Activa/desactiva las guías de cruz |
| **Lupa** | Activa/desactiva la lupa de captura |
| **Detección de ventanas** | Activa/desactiva la detección inteligente de ventanas |
