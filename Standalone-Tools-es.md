[English](Standalone-Tools) · **Español**

# Herramientas

CyberSnap incluye **OCR**, **Selector de color**, **QR y códigos de barras**, **Regla**, **Zoom** y **Fijar en pantalla (Pin)**. Inícialas desde la bandeja, el widget, la barra de captura o un atajo global configurable. Cada herramienta tiene una sola asignación de atajo en Configuración → Teclado → Herramientas, sin asignar por defecto; la barra de captura muestra esa misma asignación.

El Selector de color, la Regla, el Escáner de códigos de barras / QR y el OCR empiezan todos como superposiciones a pantalla completa.

- Un banner de instrucciones explica el gesto, y **clic derecho o `Esc`** cierra la superposición.
- A continuación, el Selector de color y el Escáner de códigos de barras / QR ceden el paso a una ventana de resultados dedicada (la ventana de Detalle de color y la ventana de Resultado QR, respectivamente), cada una con la barra de título estándar de la suite: una insignia de acento, un menú **Más** e interruptores dentro de la ventana.

---

## Selector de color

Muestrea cualquier píxel de tu pantalla con una lupa en directo.

### Cómo usarlo
1. Inicia el Selector de color (mediante atajo, bandeja, widget o superposición de captura)
2. Una lupa sigue al cursor mostrando una cuadrícula ampliada de 11×11 píxeles con cruz
3. Haz clic izquierdo para muestrear el píxel bajo el cursor
4. El valor `HEX` (p. ej. `#00F2FF`) se copia al portapapeles, se guarda en el historial de colores y se muestra en una notificación con una muestra de color más los valores `R / G / B`
5. Clic derecho o `Esc` para cancelar

### Notas
- La lupa muestrea la pantalla en directo (~30 ms de refresco)
- Los colores elegidos aparecen en el historial de la Galería junto a las capturas

### Ventana de Detalle de color (opcional)
En lugar de solo la notificación, tras cada selección puede abrirse una ventana de detalle opcional. Usa la barra de título estándar de la suite (insignia de acento, menú **Más**) y guarda sus ajustes en una sección plegable de **Opciones avanzadas**:
- Filas HEX/RGB/HSL con copia por fila, información de contraste y vista previa del formato favorito
- Muestras recientes y elegir otro color desde la pantalla
- Opciones: **Auto-copiar**, **Incluir # en HEX**, **Mostrar esta ventana**, **Formato favorito**

El menú **Más** de la barra de título contiene las acciones del selector de color: expandir/plegar **Opciones avanzadas** y **Elegir otro color...** (de vuelta a la pantalla).

---

## Regla

Mide distancias en píxeles sobre una captura congelada de tus monitores.

### Cómo usarlo
1. Inicia la Regla (mediante atajo, bandeja, widget o superposición de captura)
2. La pantalla se congela; **haz clic y arrastra** para dibujar una medición
3. La etiqueta de la medición muestra la distancia en píxeles (más ancho × alto del tramo)
4. Vuelve a dibujar para añadir más mediciones, o arrastra una regla ya fijada para **moverla** / arrastra sus extremos para **redimensionarla**
5. Mantén **Shift** mientras arrastras para fijar el ángulo (ajuste a 45°)
6. Clic derecho o `Esc` para cerrar; la etiqueta también tiene botones de cerrar/salir

### Menú contextual (clic derecho)
| Elemento | Acción |
|---|---|
| **Nueva regla** | Inicia otra medición |
| **Eliminar regla** | Quita la regla que está bajo el cursor |
| **Capturar pantalla actual (`Enter`)** | Captura la(s) pantalla(s) con las mediciones incrustadas |

### Configuración
| Ajuste | Descripción |
|---|---|
| **Capturar todas las pantallas** (`RulerCaptureAllScreens`) | Al capturar con `Enter` en configuración multipantalla: todas las pantallas frente a solo la(s) pantalla(s) que ocupa la regla |
| **Activar menú contextual** (`RulerContextMenuEnabled`) | Si está desactivado, el clic derecho sale de la regla en lugar de mostrar el menú |

---

## Escáner de códigos de barras / QR

Decodifica códigos de barras y códigos QR de tu pantalla.

### Cómo usarlo
1. Inicia el Escáner (mediante atajo, bandeja, widget o superposición de captura)
2. Aparece una superposición de captura atenuada; arrastra un rectángulo alrededor del código
3. CyberSnap decodifica el contenido en segundo plano con una animación de línea de escaneo
4. El resultado se abre en la **ventana de Resultado QR** independiente

### Cómo usarlo (sobre una captura)
1. Haz una captura que contenga un código de barras
2. El escáner detecta y decodifica automáticamente cualquier código
3. Los resultados aparecen junto a la captura

### Tipos de código admitidos
| Tipo | Descripción |
|---|---|
| **Código QR** | Código matricial 2D |
| **Code 128** | Código lineal de alta densidad |
| **Code 39** | Código lineal alfanumérico |
| **EAN-13 / EAN-8** | Códigos de producto minorista |
| **UPC-A / UPC-E** | Códigos universales de producto |
| **Data Matrix** | Código matricial 2D |
| **PDF417** | Código 2D lineal apilado |
| **Aztec** | Código matricial 2D |
| **ITF (Interleaved 2 of 5)** | Código lineal numérico |

### Acciones del resultado
Tras la decodificación, puedes:
- **Copiar** el texto decodificado al portapapeles
- **Abrir URL** — Si el contenido es una URL, ábrela en el navegador
- **Buscar** — Busca el texto decodificado en la web
- **Guardar** — Guarda el resultado en el historial

Los resultados se abren en la **ventana de Resultado QR** independiente, con una animación de línea de escaneo durante la decodificación.

---

## OCR

Extrae texto de cualquier región de la pantalla sin hacer antes una captura. La documentación completa está en la página [OCR y traducción](OCR-and-Translation).

### Cómo usarlo
1. Inicia OCR (mediante su atajo configurado, bandeja, widget o superposición de captura)
2. Aparece una superposición de captura atenuada; arrastra un rectángulo alrededor del texto (la detección inteligente de ventanas puede sugerir la región)
3. Windows OCR extrae el texto en segundo plano con una animación de línea de escaneo; la selección permanece visible mientras se procesa
4. El resultado se abre en la **ventana de Resultado OCR**: texto editable y acciones de copiar / traducir / buscar

### Notas
- El menú contextual de la superposición, el pie de la ventana de resultados de OCR y Configuración comparten la preferencia independiente `OcrAutoCopyToClipboard`. Los demás tipos de resultado conservan sus propias opciones de autocopia. Desactivar la autocopia habilita la ventana de resultados de OCR.
- El idioma de OCR sigue automáticamente el idioma de visualización de Windows (`OcrLanguageTag = auto`), o ajústalo manualmente; consulta [OCR y traducción](OCR-and-Translation)

---

## Zoom

Congela el monitor bajo el puntero y amplía los detalles pequeños sin cambiar de app. Inicia Zoom desde la bandeja, el widget, la barra de captura o su atajo global opcional.

1. Zoom empieza en **2×** por defecto. Mueve el mouse para desplazarte; usa la rueda o `+` / `-` para cambiar la ampliación entre **1.25× y 4×**.
2. Pulsa `C` o tu atajo de captura de área configurado para seleccionar una región. Pulsa `Enter` para abrir la confirmación con toda la vista ampliada seleccionada.
3. Ajusta la selección o anota con la barra de captura normal y confirma. El guardado, el portapapeles, el Editor, la Galería y la Vista previa opcional siguen tus preferencias de captura.
4. Cancelar la selección o la confirmación devuelve al mismo nivel y encuadre de Zoom. `Esc` o clic derecho sale de Zoom.

`Ctrl+C` copia la vista actual y `Ctrl+S` la guarda directamente. Configuración → Herramientas → Zoom controla la ampliación inicial, el suavizado, la animación y la barra de ayuda opcional (activada por defecto).

---

## Fijar en pantalla (Pin)

Mantén visibles una o más referencias de imagen temporales mientras trabajas. Inicia **Fijar en pantalla (Pin)** desde la bandeja, el widget, la barra de captura o su atajo global opcional. Elige una región, una imagen del portapapeles o un archivo de imagen; Vista previa y Galería también pueden enviar imágenes a Fijar en pantalla (Pin).

- La captura de región usa la selección, la confirmación y las anotaciones normales. Desde la barra de captura, Fijar en pantalla (Pin) reutiliza la imagen de pantalla congelada.
- El selector de origen atenúa el escritorio un **40%**, se centra en el monitor seleccionado a su escala DPI y da una respuesta sutil cuando haces clic fuera. La importación desde el portapapeles se desactiva cuando no hay ninguna imagen disponible; su tooltip explica por qué.
- Arrastra una referencia entre monitores. La escala de imagen se refiere a los píxeles de la imagen, así que cambiar el DPI del monitor no modifica el zoom seleccionado.
- Al pasar el mouse aparecen **Copiar**, **Más** y **Cerrar**. El clic derecho abre el menú completo, incluidos guardar, Editor, opacidad, restablecer y **Ajustes de Pin...**; los menús permanecen en el monitor de la referencia.

| Control | Acción |
|---|---|
| Rueda o `+` / `-` | Cambia el zoom en pasos del 10% |
| `Ctrl` + rueda o `Ctrl` + `+` / `-` | Cambia la opacidad en pasos del 10% (10–100%) |
| `Ctrl+C` | Copia la imagen original |
| `Ctrl+S` | Guarda la imagen original |
| Clic central o `0` | Restablece el zoom al 100% y la opacidad al 100% |
| `Esc` | Cierra la referencia enfocada |
| `Shift+F10` o tecla Menú | Abre el menú contextual |

Configuración → Herramientas → Pin controla la escala inicial, el suavizado, siempre visible, la inclusión en capturas, la **Sombra de la ventana** y el **Borde de la imagen**. La sombra y el borde están **activados por defecto** y actualizan las referencias ya abiertas. El borde al pasar el mouse sigue visible cuando el borde normal está desactivado. Las referencias y sus sombras se excluyen de las capturas por defecto.

Las referencias son temporales: abrir una no la guarda automáticamente en Galería y cerrarla no conserva una sesión de Fijar en pantalla (Pin). Usa Guardar cuando quieras conservar un archivo.

---

## Ajustes y atajos de las herramientas

| Ajuste | Ubicación | Descripción |
|---|---|---|
| **Atajos de herramientas** | Configuración → Teclado → Herramientas | Una asignación global por herramienta, usada también por la barra de captura; sin lanzadores locales O/C/Q/R duplicados |
| **Regla: capturar todas las pantallas** | Configuración → Herramientas → Regla | Alcance de la captura con `Enter` en configuraciones multipantalla |
| **Regla: menú contextual** | Configuración → Herramientas → Regla | El clic derecho muestra el menú o sale |
| **OCR: autocopia** | Menú contextual de la superposición + Configuración | Copia el texto reconocido automáticamente |

Durante la captura, `Tab` / `Shift+Tab` recorre los botones visibles de la barra y `Space` activa el botón enfocado, mientras que `Enter` confirma la captura. Los atajos de anotación y los controles de confirmación conservan sus funciones propias de cada etapa.
