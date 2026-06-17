# Guía de configuración IDSE IMSS en VM (Windows 10 + Proxmox)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20738530.svg)](https://doi.org/10.5281/zenodo.20738530)

Guía técnica para resolver los problemas de compatibilidad del portal **IDSE** del **IMSS** (Instituto Mexicano del Seguro Social) - específicamente el trámite de renovación de certificado digital en sistemas Windows modernos, mediante una máquina virtual dedicada en Proxmox VE.

## Contexto

El portal IDSE (`idse.imss.gob.mx`) depende de tecnología obsoleta (applets de Java y controles ActiveX) que los navegadores y versiones de Java modernos ya no soportan de forma nativa. Esto provoca fallas frecuentes durante la renovación del certificado digital patronal, entre ellas:

- El instalador `javapolicy.exe` se niega a ejecutarse pese a permisos de administrador.
- El botón "Examinar" para cargar la llave privada no responde.
- Bloqueos de seguridad de Java al cargar el applet de firma (`applet_firma`), incluso con la configuración de seguridad en su nivel más permisivo.

Esta guía documenta una solución reproducible de extremo a extremo, incluyendo la causa raíz menos obvia del problema: una restricción de seguridad de Oracle Java que **rechaza por política cualquier firma SHA-1 generada después del 1 de enero de 2019** y el applet de firma del IDSE sigue firmado con SHA-1, por lo que cualquier intento de uso en 2019 o después falla, sin importar la configuración de Internet Explorer, Java Control Panel, o ActiveX.

## Contenido

- [`GUIA.md`](GUIA.md) — guía completa paso a paso (también disponible en formato Word: [`GUIA.docx`](GUIA.docx))
- [`assets/`](assets/) — capturas de pantalla del proceso (datos sensibles difuminados)

![Menú IDSE tras autenticación exitosa con el certificado renovado](assets/02_menu_idse_blurred.png)

## A quién le sirve

Contadores públicos, abogados fiscalistas, despachos de nómina, área de Sistemas y cualquier persona obligada a usar el portal IDSE para movimientos afiliatorios, emisión, SUA, o renovación de certificado digital, que enfrenta fallas de compatibilidad en equipos con Windows 10/11 y navegadores actualizados.

## Aviso importante

Esta guía implica reducir deliberadamente el nivel de seguridad de Java e Internet Explorer (deshabilitar verificación de revocación de certificados, deshabilitar restricciones de algoritmos criptográficos débiles como SHA-1, habilitar controles ActiveX sin restricción). **Esto solo es razonable en una máquina virtual aislada y dedicada exclusivamente a este trámite gubernamental específico**, nunca debe aplicarse en un equipo de uso general o de producción, dado que debilita protecciones de seguridad legítimas.

Esta guía no está afiliada al IMSS ni a Microsoft, Oracle, u Oracle Java. Es documentación técnica independiente basada en pruebas reales, ofrecida sin garantía. El usuario es responsable de evaluar los riesgos de seguridad antes de aplicar estos cambios.

## Cómo citar

Si usas esta guía en trabajo académico o profesional, por favor cita la versión correspondiente vía su DOI de Zenodo (ver badge arriba una vez publicado el primer release).

## Contribuciones

El portal IDSE cambia de proveedor de applet periódicamente (de SeguriData a Metatrust, por ejemplo), lo que puede requerir ajustes a esta guía. Issues y pull requests son bienvenidos, especialmente reportando si los pasos siguen funcionando tras cambios en el portal.

## Licencia

Este trabajo está bajo licencia [Creative Commons Atribución 4.0 Internacional (CC-BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es).

Eres libre de compartir y adaptar el material, incluso con fines comerciales, siempre que des crédito apropiado, proporciones un enlace a la licencia, e indiques si se realizaron cambios.

## Autor

David Nieto 
X: [@david_nieto01](https://x.com/david_nieto01)
