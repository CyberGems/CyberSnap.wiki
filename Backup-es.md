[English](Backup) · **Español**

# Copias de seguridad

CyberSnap tiene dos capas de protección: copias automáticas de ajustes y logros, y una exportación manual de ajustes. Las capturas y grabaciones **no** forman parte de ninguna de las dos; para conservar las imágenes hay que copiar la carpeta de datos. Todo se configura en **Configuración → Respaldo y Datos**.

## Copias automáticas

| Ajuste | Opciones / Predeterminado |
|---|---|
| **Activar copias automáticas** | Activado por defecto |
| **Frecuencia de copia** | Al iniciar / **Diaria** / Semanal / Mensual |
| **Copias a conservar** | 1–50, **3** por defecto |
| **Carpeta de copias** | `%APPDATA%\CyberSnap\backups` por defecto; elige una carpeta personalizada o restablece la predeterminada |

- Las copias se ejecutan mientras CyberSnap está abierto. Un intervalo perdido genera una copia de recuperación la próxima vez que se abre la aplicación.
- Un destino personalizado no disponible informa de un error en lugar de escribir en otro sitio sin avisar.
- La tarjeta muestra la última y la próxima copia y la acción **Crear copia ahora**. **Copias disponibles** lista cada archivo con su fecha y tamaño, y sus acciones **Restaurar** / **Eliminar**; **Actualizar** recarga la carpeta.
- Los archivos usan marcas de tiempo locales, por ejemplo `CyberSnap-backup-2026-10-20_07-39-11.json`. Las copias creadas en el mismo segundo reciben sufijos cortos como `_2`, y los nombres antiguos siguen admitiéndose.
- Las copias se escriben de forma atómica y se comprueba su integridad antes de eliminar las anteriores verificadas. Las copias dañadas permanecen visibles para inspección y no se pueden restaurar.
- Antes de restaurar se crea una copia verificada `CyberSnap-recovery-...json` de los ajustes y logros actuales. La copia de recuperación más reciente se conserva aparte del límite normal de retención, y la restauración mantiene las credenciales y las preferencias de copia actuales.

Las copias gestionadas contienen ajustes y logros, excluyen credenciales, capturas y grabaciones, y usan un formato de archivo verificado que se restaura con su acción **Restaurar**.

## Copia manual

| Acción | Comportamiento |
|---|---|
| **Exportar** | Guarda ajustes y logros como `CyberSnap-settings.json`, con las claves de API y las contraseñas ocultas |
| **Importar** | Carga un archivo JSON de ajustes exportado antes, reemplaza los ajustes y revierte si algo falla |

Usa **Importar** solo para exportaciones manuales; las copias automáticas gestionadas se restauran con **Restaurar**.

## Copiar toda la carpeta de datos

Las capturas, grabaciones y la galería viven en `%APPDATA%\CyberSnap` (roaming) y no están incluidas en las copias de ajustes:

1. Cierra CyberSnap
2. Copia toda la carpeta `%APPDATA%\CyberSnap`
3. Guarda la copia en un lugar seguro

Para restaurar, cierra la aplicación, reemplaza la carpeta con tu copia y vuelve a abrir CyberSnap.

## Relacionado

- [Archivos de configuración](Configuration-Files-es) — todos los archivos y carpetas que usa CyberSnap
- [Configuración](Settings-es) — la pestaña Respaldo y Datos y el restablecimiento de fábrica
- [Galería](Gallery-es) — dónde se guardan y gestionan las capturas
