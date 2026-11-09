[English](Upload-and-Share) · **Español**

# Subida y compartición

CyberSnap sube las capturas a **4 familias de proveedores** (FTP, SFTP, compatible con S3 y Webhook comparten una única ranura de *Destino personalizado*; ImgBB, Imgur y CyberSnap Share tienen la suya propia). Los secretos del usuario se cifran con DPAPI dentro de `settings.json` (consulta [Archivos de configuración](Configuration-Files)).

---

## Proveedores admitidos

| Proveedor | Protocolo | Ideal para |
|---|---|---|
| **FTP** | FTP/FTPS (destino personalizado) | Servidores autoalojados, alojamiento web |
| **SFTP** | SSH File Transfer (destino personalizado) | Subidas seguras a servidores |
| **Compatible con S3** | API de S3 (destino personalizado) | AWS S3, MinIO, Wasabi, Backblaze B2 |
| **ImgBB** | REST API | Alojamiento de imágenes gratuito (funciona de fábrica con la clave compartida) |
| **Imgur** | REST API | Compartir en comunidad: solo aparece en la lista cuando aportas tu propio Client-ID |
| **Webhook** | HTTP POST (destino personalizado) | Integraciones personalizadas, automatización |
| **CyberSnap Share** | Propietario | Enlaces temporales integrados (proveedor predeterminado, TTL de 48h) |

Solo existe **un** destino personalizado a la vez; elige su protocolo y rellena los campos de ese protocolo.

---

## Configuración de proveedores

Todas las pestañas de proveedores están en Configuración → Subidas y llevan un botón **Probar subida**.

### FTP (Personalizado → FTP)
| Ajuste | Predeterminado |
|---|---|
| **Servidor / puerto** | Host obligatorio; puerto en blanco = valor predeterminado del protocolo (21) |
| **Usuario / contraseña** | Contraseña cifrada con DPAPI |
| **Directorio remoto** | Carpeta de destino (se crea automáticamente) |
| **Base de URL pública** | Prefijo del enlace para compartir resultante |
| **Sufijo único en colisión** | Desactivado (sobrescritura activada de forma predeterminada) |
| **Usar TLS** | Activado |
| **Modo pasivo** | Activado (compatible con cortafuegos/NAT) |
| **Permitir certificado inseguro** | Desactivado |

### SFTP (Personalizado → SFTP, el protocolo predeterminado)
Los mismos host / puerto (22) / usuario / contraseña / directorio remoto / base de URL pública / sufijo de colisión que FTP, más:
| Ajuste | Descripción |
|---|---|
| **Archivo de clave privada** | Ruta opcional al archivo de clave (frase de contraseña más abajo) |
| **Frase de contraseña de la clave privada** | Cifrada con DPAPI |
| **Clave de host de confianza (SHA256)** | Fijada en la primera conexión; botón **Restablecer** para volver a fijarla |

### Compatible con S3 (Personalizado → S3)
| Ajuste | Descripción |
|---|---|
| **Endpoint / Región / Bucket** | Ubicación de destino (cualquier host compatible con S3) |
| **Clave de acceso / Clave secreta** | Cifradas con DPAPI (en la configuración también existe un campo de token de sesión) |
| **Prefijo de clave** | Prefijo de carpeta opcional |
| **Forzar estilo de ruta** | Para hosts estilo MinIO |
| **Hacer público** | Establece una ACL pública (se reintenta sin ACL cuando el bucket lo impide) |
| **Base de URL pública** | Campo compartido del destino personalizado para el enlace resultante |

> No hay campo de CDN ni de dominio personalizado; la base de URL pública de arriba es la que da forma al enlace.

### ImgBB
| Ajuste | Descripción |
|---|---|
| **Usar mi propia clave de API** | Desactivado = clave compartida de fábrica (sujeta a cuotas compartidas) |
| **Clave de API** | Tu clave de ImgBB, cifrada con DPAPI |

> No hay opción de caducidad; las subidas persisten según la propia política de ImgBB.

### Imgur
| Ajuste | Descripción |
|---|---|
| **Usar mi propio Client-ID** | Desactivado = Imgur queda oculto por completo de las opciones de compartir |
| **Client-ID** | El ID de tu aplicación de Imgur, cifrado con DPAPI |

> No hay opción de álbum.

### Webhook (Personalizado → Webhook)
| Ajuste | Descripción |
|---|---|
| **URL del endpoint** | Endpoint `https://` completo (solo POST) |
| **Token Bearer** | Opcional; cifrado con DPAPI |
| **Modo de cuerpo** | `multipart/form-data` con campo de imagen, o `application/json` con carga base64 |
| **Nombre del campo de archivo** | Nombre del campo de formulario (predeterminado `image`) |

> No hay opción PUT, ni encabezados personalizados, ni plantilla de cuerpo; solo los dos modos de cuerpo anteriores.

### CyberSnap Share
| Ajuste | Descripción |
|---|---|
| **URL del servidor Share** | Vacío = host oficial `cybersnap.cybergems.org` |
| **Usar mi propia clave de API de Share** | Desactivado = clave compartida de fábrica |
| **Clave de API** | Clave personal opcional, cifrada con DPAPI |

---

## Configuración de subida (subpestaña General)

| Ajuste | Predeterminado |
|---|---|
| **Proveedor predeterminado** | CyberSnap Share |
| **Formato de imagen** | PNG o JPEG para subir |
| **Calidad JPEG** | 90 |
| **Abrir enlace tras la subida** | Desactivado |

> No hay ajustes de redimensionado previo, tiempo de espera ni número de reintentos. Aun así se aplican límites estrictos: **10 MB** de carga máxima (*"La imagen es demasiado grande, prueba con JPEG"*), **3 s** mínimo entre subidas, **50 uploads/day** con claves compartidas, tiempo de espera HTTP de 120 s.

### Comportamiento posterior a la subida
- La URL para compartir se copia automáticamente al portapapeles
- Notificación emergente con la URL (y una opción **Abrir en el navegador** cuando el alternador de arriba está activado)
- La URL se registra en la entrada del historial
- La primera subida a un host **de terceros** muestra un cuadro de diálogo de confirmación (se puede suprimir con *No mostrar de nuevo*; se restablece en Configuración → Editor → Diálogos)

---

## Seguridad de las credenciales

- **Tus secretos** se guardan cifrados con DPAPI (ámbito `CurrentUser` + entropía de la app) dentro de `settings.json`: solo se descifran para el mismo usuario de Windows en la misma máquina, y las exportaciones los ocultan.
- **Las claves compartidas integradas** (alternativas de ImgBB / Share) son textos cifrados AES-GCM incrustados en la app.
- Los registros ocultan los secretos automáticamente.

---

## Flujo de compartición

1. Captura o abre una imagen en el editor
2. Haz clic en **Compartir** (o usa la compartición automática) y elige un proveedor (o el predeterminado)
3. Los hosts de terceros confirman una vez (ver arriba)
4. El progreso de la subida se muestra en el área de notificaciones
5. Si tiene éxito: la URL en el portapapeles, notificación emergente con opciones y la URL en la entrada del historial

---

## Servidor CyberSnap Share

Para el autoalojamiento, CyberSnap incluye un servidor de compartición basado en PHP (`services/cybersnap-share`):

- **TTL:** 48 horas (`ttl_hours`, 24 o 48)
- **Límite de tasa:** 80/day en la configuración de ejemplo
- **Autenticación por clave de API**
- **Limpieza automática** mediante cron cada hora (`cleanup.php`)

Consulta el [README de CyberSnap Share](https://github.com/CyberGems/CyberSnap/tree/main/services/cybersnap-share) para ver las instrucciones de despliegue.
