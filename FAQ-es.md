[English](FAQ) · **Español**

# Preguntas frecuentes

Preguntas generales sobre las funciones, la configuración y la solución de problemas de CyberSnap.

---

## General

### ¿Qué es CyberSnap?
CyberSnap es una suite de captura y anotación de pantalla para Windows con herramientas vectoriales, OCR de alta velocidad, grabación de pantalla y un selector de color, pensada para usuarios ocasionales y avanzados (.NET 10 / WPF). Combina funciones profesionales de captura, edición y compartición en una sola aplicación gratuita y de código abierto.

### ¿CyberSnap es gratuito?
Sí. CyberSnap es totalmente gratuito y de código abierto bajo la licencia GPL-3.0-only. No hay funciones de pago, anuncios ni rastreo. Puedes ayudar a que siga siendo gratuito [aquí](https://github.com/CyberGems/CyberSnap#%EF%B8%8F-donate).

### ¿Qué versiones de Windows son compatibles?
Windows 10 (compilación 19041) o posterior, incluido Windows 11. El instalador y el ZIP portable publicados son x64; x86 y ARM64 solo se declaran como destinos de compilación.

### ¿Cuánto espacio en disco necesita CyberSnap?
La aplicación en sí necesita aproximadamente 100 MB. El historial de capturas y las imágenes requieren espacio adicional según tu uso. Puedes configurar límites de retención.

---

## Captura

### ¿Qué modos de captura se admiten?
- **Área** — Selecciona cualquier región rectangular
- **Ventana activa** — Captura automáticamente la ventana enfocada
- **Pantalla completa** — Captura todo el escritorio (todos los monitores)
- **Captura con desplazamiento** — Cose automáticamente una página con desplazamiento en una sola imagen
- **Grabación MP4** — Graba la pantalla en vídeo
- **Grabación GIF** — Graba la pantalla en un GIF animado

### ¿Cómo capturo una ventana concreta?
1. Inicia la captura de área
2. Pasa el mouse sobre la ventana de destino; se resaltará
3. Haz clic para capturar solo esa ventana
4. O usa el atajo **Ventana activa** dedicado

### ¿Puedo capturar varios monitores?
Sí. La captura de pantalla completa captura todos los monitores. También puedes seleccionar regiones que abarquen varios monitores.

### ¿Por qué la captura con desplazamiento no funciona en mi aplicación?
La captura con desplazamiento requiere que la ventana de destino responda a los eventos de la rueda del mouse. Algunas aplicaciones (juegos, reproductores de vídeo) no lo admiten. Prueba en su lugar la captura de área estándar.

---

## Edición

### ¿Puedo editar capturas de otras aplicaciones?
Sí, de cualquiera de estas formas:
- Arrastra y suelta una imagen en el editor de CyberSnap
- Línea de comandos: `CyberSnap.exe --editor "path\to\image.png"`
- Abre el editor y usa **Abrir**, **Pegar** o **Nuevo lienzo**

### ¿A qué formatos de archivo puedo exportar?
- **PNG** — Sin pérdida, mejor calidad
- **JPEG** — Archivos más pequeños con calidad ajustable
- **PDF** — Exportación a documento de una página con opciones de página

### ¿Cómo desenfoco información sensible?
1. Abre la captura en el editor
2. Selecciona la herramienta **Desenfocar**
3. Dibuja sobre el área que quieres ocultar
4. El desenfoque es permanente una vez guardado

---

## OCR y traducción

### ¿Qué idiomas admite el OCR?
CyberSnap usa el motor Windows OCR y los idiomas de reconocimiento instalados en tu sistema. El idioma se elige automáticamente a partir del idioma de visualización de Windows, o puedes configurarlo manualmente en Configuración.

### ¿Qué precisión tiene el OCR?
La precisión depende de la calidad de la imagen. Para obtener los mejores resultados:
- Usa capturas de alta resolución
- Asegúrate de que haya buen contraste entre el texto y el fondo
- Evita el texto inclinado o girado
- Selecciona el idioma de OCR correcto

### ¿Puedo traducir el texto extraído?
Sí. Después del OCR, haz clic en **Traducir** en la ventana de resultados de OCR. CyberSnap admite los proveedores de traducción Google Translate y MyMemory.

### ¿Por qué el OCR no detecta ningún texto?
- Puede que la imagen no contenga texto reconocible
- Puede que el idioma de OCR no coincida con el idioma del texto
- Puede que la calidad de la imagen sea demasiado baja
- Prueba a ajustar el contraste o la resolución

---

## Subida y compartición

### ¿Dónde puedo subir las capturas?
- **FTP/SFTP** — Tu propio servidor
- **Compatible con S3** — AWS S3, MinIO, Wasabi, Backblaze
- **ImgBB** — Alojamiento de imágenes gratuito
- **Imgur** — Compartición en comunidad
- **Webhook** — Integraciones personalizadas
- **CyberSnap Share** — Servidor de compartición integrado

### ¿Son seguras las credenciales de subida?
Sí. Tus credenciales están protegidas con DPAPI de Windows (ámbito CurrentUser, de modo que solo tu usuario de Windows en esa máquina puede descifrarlas) y se almacenan localmente. Nunca salen de tu máquina. Las claves compartidas de reserva integradas (ImgBB, CyberSnap Share) se distribuyen como textos cifrados AES-GCM incrustados en la app.

### ¿Por qué falló mi subida?
Motivos habituales:
- Credenciales no válidas: comprueba el usuario, la contraseña o la clave API
- Problemas de red: comprueba tu conexión a internet
- Archivo demasiado grande: algunos proveedores tienen límites de tamaño
- Tiempo de espera del servidor agotado: aumenta el tiempo de espera en la configuración

### ¿Puedo usar CyberSnap Share sin mi propio servidor?
El servidor predeterminado de CyberSnap Share lo proporciona CyberGems. Para alojarlo tú mismo, consulta la [documentación de CyberSnap Share](https://github.com/CyberGems/CyberSnap/tree/main/services/cybersnap-share).

---

## Actualizaciones

### ¿Cómo funcionan las actualizaciones?
CyberSnap puede buscar una versión nueva poco después de iniciarse. Un aviso flotante muestra las novedades y permite iniciar o cancelar la descarga, continuar en segundo plano o instalar una actualización lista. Acerca de muestra el resultado de la búsqueda. Usa el indicador de actualización del menú de la bandeja o del widget para volver a abrir el aviso.

### ¿Puedo omitir una versión de actualización?
Sí. Elige **Omitir versión** en el aviso flotante para ocultar el aviso y los indicadores de esa versión. Una búsqueda manual desde Acerca de puede volver a mostrar la misma versión.

### ¿Puedo instalar o actualizar CyberSnap con WinGet?
Sí. El identificador del paquete es `CyberGems.CyberSnap`:

- Instalar: `winget install --id CyberGems.CyberSnap --exact --source winget`
- Actualizar: `winget upgrade --id CyberGems.CyberSnap --exact`
- Desinstalar: `winget uninstall --id CyberGems.CyberSnap --exact`

WinGet ejecuta el mismo instalador por usuario. Para instalaciones por script, añade `--silent --accept-package-agreements --accept-source-agreements`.

### ¿Por qué WinGet muestra una versión anterior a la de GitHub?
Cada versión pasa por la revisión de moderadores voluntarios antes de aparecer en la fuente comunitaria. Mientras una solicitud espera en la cola de revisión, las versiones nuevas mantienen la versión en cola en lugar de reemplazarla, porque un commit nuevo reiniciaría la revisión.

Por eso el catálogo puede ir por detrás de [Releases](https://github.com/CyberGems/CyberSnap/releases/latest). Consulta la versión publicada con `winget show --id CyberGems.CyberSnap --exact` o usa la última versión si necesitas la compilación más reciente.

---

## Solución de problemas

### Windows muestra un aviso de SmartScreen al instalar
Es esperado en los releases nuevos hasta que Windows construya suficiente reputación para el archivo; consulta [Instalación y configuración](Installation-and-Setup#windows-smartscreen): haz clic en **Más información** y luego en **Ejecutar de todos modos**.

### Los atajos no funcionan
- Comprueba si el atajo entra en conflicto con otra aplicación
- Verifica que los atajos estén configurados en Configuración
- Reinicia CyberSnap después de cambiar los atajos
- Algunas aplicaciones (juegos) pueden capturar los atajos en exclusiva

### CyberSnap no inicia
- Usa el instalador oficial o extrae el ZIP portable completo. Ambos incluyen .NET 10 Desktop Runtime y FFmpeg; no se requiere instalar el runtime por separado.
- Revisa el Visor de eventos de Windows en busca de errores
- Para una compilación desde el código fuente, instala .NET 10 Desktop Runtime o publica una versión autónoma. Los paquetes oficiales por usuario se ejecutan sin privilegios de administrador.
- Comprueba que el antivirus no esté bloqueando la aplicación

### Las capturas salen negras o en blanco
- Algunas aplicaciones usan aceleración por hardware que impide la captura
- Prueba a desactivar la aceleración por hardware en la aplicación de destino
- En portátiles, asegúrate de que CyberSnap usa la GPU dedicada

### El Widget de captura no está visible
- Comprueba Configuración → Widget → Mostrar widget
- Puede que el widget esté detrás de otras ventanas siempre visibles
- Verifica que el widget esté anclado al borde correcto del monitor

### No veo el icono de la bandeja
- Windows oculta los iconos nuevos detrás del desbordamiento (`^`). Arrastra CyberSnap a la barra de tareas o usa el botón **Abrir Configuración de Windows** del consejo de primer uso
- En cualquier momento: **Configuración → General → Sistema → Mantén CyberSnap visible en la bandeja** abre la configuración de la barra de tareas y abre automáticamente *«Seleccionar qué iconos aparecen en la barra de tareas»*
- Busca `pintrayicon` en la búsqueda de Configuración para ir directo a la fila

### ¿Por qué las capturas nuevas se apilan en lugar de reemplazar la vista previa?
- Desde la v1.13 la vista previa admite hasta 15 capturas como pestañas. Cambia entre ellas con un clic o `Ctrl+Tab`, cierra una con `Ctrl+W` y haz clic derecho para Cerrar / Cerrar todas / Reabrir última cerrada
- La cuenta atrás de autocierre solo funciona con una sola pestaña

### ¿Por qué Space/Enter no llegan a mi app mientras grabo?
- Durante la grabación, Space/Enter se dirigen a la barra de grabación (pausa/detener) para que no hagas clic por accidente en botones de la app que se está grabando

### ¿Dónde está la Ayuda cuando la necesito?
- El menú de cada ventana (Configuración, Galería, Editor, Vista previa, Recortador de vídeo, resultado de OCR, Widget de captura) tiene un submenú **Ayuda** con la página contextual del wiki, el sitio web de CyberGems, la comprobación de actualizaciones y Acerca de

### Alto uso de CPU durante la grabación
- Reduce la calidad de grabación o la tasa de fotogramas
- Usa una región de grabación más pequeña
- Cierra las aplicaciones innecesarias
- Usa MP4 en lugar de GIF para grabaciones largas

---

## Privacidad y seguridad

### ¿CyberSnap recopila algún dato?
CyberSnap no tiene telemetría. Cuando capturas, editas o guardas una imagen localmente, se queda en tu PC. Si usas **CyberSnap Share**, la app sube la captura para generar un enlace. En el servicio oficial de CyberGems, el enlace caduca a las 48 horas. Hasta entonces, cualquiera que tenga el enlace puede ver la imagen.

### ¿Qué datos se almacenan localmente?
- Imágenes de capturas y grabaciones
- Texto extraído con OCR
- Configuración y preferencias
- Credenciales de subida (cifradas)
- Base de datos del historial

### ¿Puedo usar CyberSnap sin conexión?
Sí. CyberSnap funciona totalmente sin conexión para capturar, editar y hacer OCR. Solo la comprobación automática de actualizaciones (activada por defecto y desactivable en Configuración), las subidas y la traducción usan internet.

### Política de privacidad

La declaración completa de la app, con la lista de conexiones automáticas y cómo desactivarlas, está en [PRIVACY.es.md](https://github.com/CyberGems/CyberSnap/blob/main/PRIVACY.es.md). La declaración general de la suite está en [cybergems.org/es/privacy](https://cybergems.org/es/privacy).

---

## Contribuir

### ¿Cómo informo de un error?
Abre un issue en [GitHub Issues](https://github.com/CyberGems/CyberSnap/issues) con:
- Versión de CyberSnap
- Versión de Windows
- Pasos para reproducirlo
- Comportamiento esperado vs. real

### ¿Cómo contribuyo con código?
1. Haz un fork del repositorio
2. Crea una rama de funcionalidad
3. Envía un pull request
4. Describe tus cambios en la descripción del PR

### ¿Cómo puedo ayudar con las traducciones?
Las cadenas de la interfaz están en archivos JSON bajo `src/CyberSnap/Localization/`. Envía un PR con tu traducción.

### ¿Cómo dono?
Consulta la [sección de donaciones](https://github.com/CyberGems/CyberSnap#%EF%B8%8F-donate) del README principal.

