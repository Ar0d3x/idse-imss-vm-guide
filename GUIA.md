# Configuración IDSE IMSS en VM Windows 10 — Guía de solución

> Guía de solución para renovación de certificado digital — Proxmox + Windows 10 64-bit
> Última actualización: 17 de junio de 2026

## Tabla de contenido

1. [Resumen del problema](#1-resumen-del-problema)
2. [Creación de la VM en Proxmox](#2-creación-de-la-vm-en-proxmox)
3. [Instalación de Windows 10](#3-instalación-de-windows-10)
4. [Instalación y configuración de Java](#4-instalación-y-configuración-de-java)
5. [Configuración de Internet Explorer 11](#5-configuración-de-internet-explorer-11)
6. [Instalación de javapolicy.exe](#6-instalación-de-javapolicyexe)
7. [Flujo completo de renovación](#7-flujo-completo-de-renovación)
8. [El archivo de certificado final](#8-el-archivo-de-certificado-final)
9. [Mantenimiento de la VM](#9-mantenimiento-de-la-vm)

---

## 1. Resumen del problema

El portal IDSE del IMSS (`idse.imss.gob.mx`) depende de tecnología obsoleta — applets de Java y controles ActiveX — que los navegadores modernos (Edge, Chrome) y las versiones recientes de Java ya no soportan de forma nativa. El problema típico inicial es que el instalador `javapolicy.exe` se niega a ejecutarse incluso con permisos de administrador, generalmente por conflictos de registro de instalaciones previas de Java en el equipo físico.

La solución más robusta y replicable es crear una máquina virtual (VM) dedicada exclusivamente a trámites de gobierno mexicano que dependan de Java/ActiveX legado (IDSE, y potencialmente otros del SAT). Esto evita arrastrar conflictos de instalaciones previas y permite tomar un snapshot una vez configurada, evitando repetir todo el proceso en cada renovación.

> **Nota:** se recomienda tomar un snapshot de la VM inmediatamente después de completar esta configuración, para no tener que repetir el proceso en la siguiente renovación.
> 
## 2. Creación de la VM en Proxmox

### 2.1 Configuración de la VM (recomendada)

- **Sistema operativo:** Windows 10 64 bits (versión 22H2 o similar, en español México)
- **CPU:** 2 vCPU, tipo `host`
- **Memoria:** 4096 MB (4 GB)
- **Disco:** 60 GB, bus **SATA** (no VirtIO, para evitar necesidad de drivers adicionales durante instalación)
- **Red:** modelo **Intel E1000** (no VirtIO, mismo motivo — reconocido nativamente por Windows)
- **BIOS:** OVMF (UEFI)
- **Machine:** q35
- **QEMU Guest Agent:** habilitado

> La ruta SATA + E1000 se eligió deliberadamente para evitar el paso de cargar drivers VirtIO durante la instalación de Windows. Para una VM de uso ligero dedicada a un solo trámite, la diferencia de rendimiento frente a VirtIO es imperceptible.

### 2.2 Orden de arranque (Boot Order)

Tras crear la VM, Proxmox puede dejar configurado el disco duro (`sata0`) como primer dispositivo de arranque en vez del CD/ISO. Antes de iniciar la VM por primera vez, verificar en **VM → Options → Boot Order** que el orden quede:

```
ide2 (CD/ISO)  →  sata0 (disco)  →  net0 (red)
```

Si la VM arranca antes de corregir esto, fallará con errores de timeout en UEFI y caerá a PXE boot. Solución: detener la VM (Stop), corregir el Boot Order, y volver a iniciar.

## 3. Instalación de Windows 10

Instalación estándar: idioma Español (México), teclado Latinoamericano, edición Windows 10 Pro, instalación personalizada (no actualización) sobre el disco completo sin particionar. Usar cuenta local (no cuenta Microsoft) vía la opción "Opciones de inicio de sesión sin conexión" para simplificar el uso de la VM.

![Instalador de Windows 10 arrancando en la VM](assets/04_instalacion_windows.png)

Tras la instalación, expulsar el ISO de instalación: **VM → Hardware → CD/DVD Drive (ide2) → Edit → "Do not use any media"**.

![Escritorio de Windows 10 recién instalado](assets/06_escritorio_windows_limpio.png)

## 4. Instalación y configuración de Java

### 4.1 Instalar Java 8 de 32 bits

Descargar el JRE de 32 bits desde:

```
https://www.java.com/es/download/manual.jsp
```

Es imprescindible la versión de **32 bits**, ya que el applet del IDSE es de 32 bits y el navegador necesita el plugin correspondiente, independientemente de que Windows sea de 64 bits (WOW64 permite la coexistencia).

> No es necesario desinstalar Java de 64 bits si ya estaba instalado — ambas versiones pueden coexistir.

### 4.2 Editar archivos de políticas de seguridad de Java

En la carpeta de instalación del JRE de 32 bits (la ruta exacta puede variar según el número de actualización):

```
C:\Program Files (x86)\Java\jre-1.8\lib\security\
```

Editar dos archivos con el Bloc de Notas ejecutado como administrador (ver [sección 4.5](#45-cómo-editar-archivos-del-sistema-como-administrador)):

- `javaws.security`
- `java.policy`

Agregar al final de **cada archivo**:

```
permission java.io.FilePermission "<<ALL FILES>>", "read";
```

### 4.3 Configurar el Panel de Control de Java

1. Abrir **"Configurar Java"** desde el buscador de Windows.
2. Pestaña **General** → Configuración → Suprimir/Borrar archivos (limpia el caché de Java por completo).
3. Pestaña **Seguridad** → Editar lista de sitios → agregar:
   - `http://idse.imss.gob.mx`
   - `http://idse.imss.gob.mx/imss/`
   - `http://sipress.imss.gob.mx`
4. Pestaña **Avanzado**:
   - Verificación de seguridad de código mixto → **"Desactivar verificación (no recomendado)"**
   - Realizar comprobaciones de revocación de certificado → **"No comprobar (no recomendado)"**

> Estas dos configuraciones bajan deliberadamente el nivel de seguridad de Java. Solo recomendable en una VM dedicada exclusivamente a este trámite, nunca en un equipo de uso general.

### 4.4 Resolver el bloqueo SHA-1 (causa raíz del error `applet_firma`)

Este fue el problema más difícil de diagnosticar de todo el proceso. Al llegar a la pantalla de firma de la Carta de Aceptación de Renovación, el applet `applet_firma` se bloqueaba con:

```
"No se ha podido validar el certificado. La aplicación no se ejecutará."
Nombre: applet_firma
```

![Diálogo de error: Aplicación bloqueada para seguridad — applet_firma](assets/03_error_applet_firma_sha1.png)

Al revisar "Más información" del error, el detalle técnico exacto era:

```
Caused by: java.security.cert.CertPathValidatorException: denyAfter constraint
check failed: SHA1 used with Constraint date: 2019-01-01; params date: [fecha actual]
used with certificate: CN=GlobalSign CodeSigning CA - G2, O=GlobalSign nv-sa, C=BE
```

**Causa raíz:** el applet del IDSE está firmado con un certificado que usa el algoritmo de hash SHA-1, el cual Oracle desactivó por política de seguridad para cualquier fecha posterior al 1 de enero de 2019 (mediante la propiedad `jdk.certpath.disabledAlgorithms` en `java.security`). Como cualquier fecha actual cae después de ese límite, Java bloquea el applet de forma incondicional, sin importar qué tan permisiva esté el resto de la configuración de seguridad.

**Solución:** editar el archivo principal de seguridad de Java:

```
C:\Program Files (x86)\Java\jre-1.8\lib\security\java.security
```

(Abrir con Bloc de Notas como administrador, nuevamente)

Buscar la propiedad `jdk.certpath.disabledAlgorithms`. El bloque original se ve así:

```properties
jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, \
    RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224, \
    include jdk.disabled.namedCurves, \
    SHA1 usage SignedJAR & denyAfter 2019-01-01
```

![Bloque jdk.certpath.disabledAlgorithms en java.security, mostrando la restricción SHA1 denyAfter 2019-01-01](assets/05_java_security_sha1_editado.png)

Eliminar la línea final de la restricción SHA1/SignedJAR, ajustando la sintaxis para que no quede una barra invertida colgando al final del bloque:

```properties
jdk.certpath.disabledAlgorithms=MD2, MD5, SHA1 jdkCA & usage TLSServer, \
    RSA keySize < 1024, DSA keySize < 1024, EC keySize < 224, \
    include jdk.disabled.namedCurves
```

Repetir el mismo tratamiento en la segunda propiedad relacionada, `jdk.jar.disabledAlgorithms`, más abajo en el mismo archivo. Original:

```properties
jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, \
    DSA keySize < 1024, include jdk.disabled.namedCurves, \
    SHA1 denyAfter 2019-01-01
```

Editado:

```properties
jdk.jar.disabledAlgorithms=MD2, MD5, RSA keySize < 1024, \
    DSA keySize < 1024, include jdk.disabled.namedCurves
```

Guardar el archivo (`Ctrl+S`), cerrar completamente Internet Explorer (todas las ventanas) y reabrir el flujo del IDSE desde cero.

> Esta es una restricción de seguridad criptográfica legítima de Oracle (SHA-1 es un algoritmo débil). Desactivarla es razonable únicamente en esta VM aislada y dedicada a un trámite gubernamental específico que aún depende de software sin actualizar — **no debe replicarse en equipos de uso general**.

### 4.5 Cómo editar archivos del sistema como administrador

Los archivos de seguridad de Java requieren permisos de administrador para guardarse, pero al hacer clic derecho sobre ellos no aparece la opción "Ejecutar como administrador" (esa opción solo aplica a ejecutables). El método correcto:

1. Buscar "Bloc de notas" en el buscador de Windows.
2. Clic derecho sobre el resultado → **"Ejecutar como administrador"** → aceptar el UAC.
3. Dentro del Bloc de Notas (ya con privilegios de admin), ir a **Archivo → Abrir**.
4. Cambiar el filtro de "Documentos de texto (*.txt)" a **"Todos los archivos (*.*)"**, ya que `javaws.security`, `java.policy` y `java.security` no tienen extensión `.txt`.
5. Navegar a la ruta del archivo, abrirlo, editar, y guardar con `Ctrl+S`.

## 5. Configuración de Internet Explorer 11

Windows 10 con Edge moderno requiere usar el "modo Internet Explorer" de Edge, o preferentemente Internet Explorer 11 nativo, para que los componentes Java/ActiveX funcionen.

### 5.1 Modo Internet Explorer en Edge

1. En Edge, ir a `edge://settings/defaultBrowser`.
2. Activar "Permitir que los sitios se vuelvan a cargar en modo Internet Explorer" → Permitir.
3. Agregar explícitamente la página del IDSE a la lista de páginas que se abren en modo IE.
4. Reiniciar Edge con el botón de reinicio que aparece tras el cambio.

> IE11 a veces redirige automáticamente a Edge sin importar cómo se abra. Si esto ocurre, usar IE11 nativo directamente en vez de pelear con el modo IE de Edge.

### 5.2 Internet Explorer 11 nativo (ruta más confiable)

Buscar "Internet Explorer" en el buscador de Windows y abrirlo directamente (no vía Edge). Navegar siempre a la URL exacta, **sin HTTPS** y con la ruta `/imss/` al final:

```
http://idse.imss.gob.mx/imss
```

> Es crítico entrar sin "https" (sin la S). El portal IDSE para renovación de certificados depende de componentes que solo funcionan sobre HTTP sin cifrar. Si el navegador redirige automáticamente a HTTPS, ver [sección 5.4](#54-si-el-navegador-fuerza-https-automáticamente).

### 5.3 Opciones de Internet — Sitios de confianza

1. Herramientas (engrane) → Opciones de Internet → pestaña **Seguridad** → seleccionar "Sitios de confianza" → botón Sitios.
2. Agregar:
   - `http://idse.imss.gob.mx/imss/`
   - `http://*.imss.gob.mx` (con comodín)
3. Establecer el nivel de seguridad de esta zona en **"Bajo"**.
4. Dentro de "Nivel personalizado" para esta zona, habilitar todos los controles relacionados con ActiveX (controles de inicialización y secuencia de comandos, descarga de controles ActiveX, ejecutar controles ActiveX y plug-ins, etc. — aproximadamente 10-12 opciones distintas).
5. Repetir la misma habilitación de controles ActiveX para la zona "Internet" general.

### 5.4 Si el navegador fuerza HTTPS automáticamente

- Verificar en Opciones de Internet → Opciones avanzadas que no haya ninguna opción forzando redirección a conexión segura.
- En Edge, revisar `edge://settings/privacy` y desactivar "Usar siempre conexiones seguras" (HTTPS-First Mode) si está activo.
- Escribir siempre la URL completa con `http://` explícito, nunca dejar que el navegador autocomplete.

## 6. Instalación de javapolicy.exe

Una vez completados los pasos 4 y 5, descargar `javapolicy.exe` desde la sección "Avisos importantes" del propio portal IDSE (estando ya en el sitio, dentro del navegador correcto en modo IE).

Ejecutar como administrador. Confirmar el cierre de Internet Explorer cuando lo solicite. El proceso puede tardar varios minutos.

> En la VM limpia (sin instalaciones previas conflictivas de Java), `javapolicy.exe` se ejecutó sin el error de "requiere permisos de administrador" que sí ocurría en el equipo físico original. La causa de aquel error original probablemente era conflicto de registro por instalaciones/desinstalaciones previas de Java en el equipo físico, no un problema de permisos real.

## 7. Flujo completo de renovación

1. Entrar a `http://idse.imss.gob.mx/imss` en Internet Explorer 11.
2. Iniciar sesión con usuario/RFC y contraseña.
3. Validar datos del patrón en pantalla.

   ![Pantalla de validación de datos del patrón y carga de Llave Privada (datos sensibles difuminados)](assets/01_datos_patron_blurred.png)

4. Cargar archivo de Llave Privada (`.key`) y contraseña — usar transferencia de USB vía Proxmox (Hardware → Add → USB Device → "Use USB Port") si los archivos están en medio físico.
5. Continuar con el típico procedimiento de renovación que se encuentra en varias guías con acceso libre. El sistema genera nuevas llaves pública/privada y descargar/firmar la Carta de Terminos y Condiciones y Carta de Aceptación de Renovación en PDF.
6. Pantalla de Firma: aquí ocurría el error `applet_firma` / SHA-1 (ver [sección 4.4](#44-resolver-el-bloqueo-sha-1-causa-raíz-del-error-applet_firma)). Resuelto, el applet carga correctamente.
7. Firmar y continuar el flujo hasta obtener el certificado final.

   ![Menú IDSE tras autenticación exitosa con el certificado renovado (registro patronal difuminado)](assets/02_menu_idse_blurred.png)

## 8. El archivo de certificado final

El certificado final descargado puede no traer extensión visible por defecto. Para verificarlo:

1. Activar extensiones de archivo: Explorador de archivos → pestaña Vista → marcar "Extensiones de nombre de archivo".
2. Si aun así no aparece extensión, revisar Propiedades del archivo → campo "Tipo de archivo".
3. El certificado es formato `.pfx` (certificado + llave privada combinados, protegido por contraseña), renombrar agregando `.pfx` manualmente al nombre del archivo.

> Respaldar el archivo `.pfx` en un gestor de contraseñas seguro (ej. Vaultwarden self-hosted o Proton Pass) además de la copia local en la VM, dado que es información sensible que habilita la firma electrónica ante el IMSS.

## 9. Mantenimiento de la VM

- Tomar un snapshot en Proxmox inmediatamente después de completar toda la configuración (**VM → Snapshots → Take Snapshot**), para evitar repetir el proceso completo en la siguiente renovación.
- Los certificados IMSS suelen requerir renovación periódica (verificar vigencia en el propio portal).
- Si en una futura renovación el portal cambia de versión de applet (de "Metatrust" a otro proveedor, como ya ocurrió antes con "SeguriData"), es probable que algunos de estos pasos — particularmente la lista de excepciones de Java y los controles ActiveX — deban repetirse o ajustarse.
- Mantener esta VM aislada de uso general; no usarla para navegación cotidiana, dado el nivel de seguridad reducido de Java e Internet Explorer que requiere este trámite específico.

---

## Licencia

CC-BY 4.0 — ver [LICENSE](LICENSE).
