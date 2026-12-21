# Preparación de TopiApps para una nueva revisión de AdSense

Última actualización: 2026-12-21

Preparar la próxima decisión con la versión publicada, el estado actual de las cuentas y datos posteriores a las mejoras.

## 1. Cloudflare: una sola versión del dominio

- [x] Activar la redirección permanente de `http://topiapps.com/*` a `https://topiapps.com/*` desde Cloudflare.
- [x] Crear un registro DNS proxied para `www`.
- [x] Crear un Bulk Redirect `https://www.topiapps.com/*` → `https://topiapps.com/*` con código `301`, conservando ruta y parámetros.
- [x] Verificar que HTTP y `www` terminan en la URL canónica HTTPS en un solo salto cuando sea posible.

La redirección por host no debe simularse dentro de `_redirects`: Cloudflare recomienda configurar DNS y Bulk Redirects para llevar `www` al dominio raíz.

## 2. Google Search Console: confirmar indexación real

- [x] Verificar la propiedad de dominio `topiapps.com`.
- [x] Enviar `https://topiapps.com/sitemap.xml` en el informe Sitemaps.
- [x] Inspeccionar las seis guías con “Inspección de URLs”. La portada ya está indexada y se sirve por HTTPS.
- [x] Solicitar indexación de la portada y la guía nueva después del despliegue.
- [x] Revisar “Indexación de páginas” y anotar las causas de exclusión; no asumir que todas son errores.
- [x] Confirmar que las URLs eliminadas ya no aparecen como páginas activas del sitio.

El usuario confirmó el 2026-09-21 que la validación de Search Console ya fue completada. Los datos detallados de rendimiento no están guardados en el repositorio.

## 3. AdSense: consentimiento y estado del sitio

- [ ] En “Privacidad y mensajes”, verificar que el mensaje para EEE, Reino Unido y Suiza esté publicado para `topiapps.com`. La última comprobación documentada del panel es de agosto.
- [x] Confirmar que `topiapps.com` aparece en “Sitios” y que el identificador de editor es `pub-9439862036060464`.
- [x] Confirmar que `ads.txt` público responde HTTP 200 y contiene el identificador esperado. Verificado el 2026-12-21.
- [ ] Confirmar el estado de `ads.txt` en el panel de AdSense. La respuesta HTTP solo acredita la configuración pública.
- [x] Mantener el cargador de AdSense solo en artículos con contenido sustancial durante la revisión. En el código local queda limitado a las 6 guías; la portada conserva la metaetiqueta oficial de la cuenta para verificación, pero no carga anuncios.
- [x] No colocar anuncios en privacidad, términos, contacto, error 404 ni páginas sin contenido editorial suficiente. Validado públicamente mediante ausencia de `pagead2.googlesyndication.com` y `adsbygoogle`.

## 4. Calidad editorial antes de reenviar

- [x] Leer cada guía en móvil y escritorio y comprobar que la tarea prometida se puede completar.
- [x] Probar calculadoras, orientador y descargas sin conexión a cuentas personales.
- [x] Verificar enlaces externos y fechas de consulta.
- [x] Corregir afirmaciones que no estén respaldadas o presentarlas como criterio editorial.
- [x] Añadir experiencia propia únicamente cuando exista evidencia real; no inventar pruebas, cifras, credenciales ni casos.
- [x] Publicar nuevas guías solo si aportan una prueba, herramienta, conjunto de datos o procedimiento distinto.
- [x] Preparar una prueba editorial real de VÉRIFICA con 39 comprobaciones, fuentes primarias, resultados y límites.
- [x] Desplegar la prueba real de VÉRIFICA y solicitar una sola indexación de la guía en Search Console (informado por el usuario el 2026-10-22).
- [x] Corregir el inventario de la biblioteca a 8 descargas y publicar localmente una matriz que distingue evidencia ejecutada, cálculos derivados y materiales por adaptar en las seis guías.
- [x] Añadir pruebas automáticas para exigir autoría, fechas, fuentes y límites en cada guía, y para impedir que el cargador de AdSense aparezca fuera de las seis guías editoriales.
- [x] Confirmar la publicación de la biblioteca del 2026-11-04, la sección de prueba real y su CSV de 39 filas. Los archivos coincidieron con el repositorio el 2026-12-21.
- [x] Preparar el cambio de enfoque con una guía de Excel, archivos ficticios, plantilla funcional y contacto para cotizar. La guía nueva y la cotización carecen de cargador de AdSense.
- [ ] Publicar y verificar en móvil y escritorio la guía de pedidos y pagos, las descargas y el enlace de cotización. Comprobar también la revisión de VÉRIFICA.

## 5. Momento de solicitar revisión

El 2026-12-21 el usuario informó otro rechazo por “Contenido de poco valor”. El aviso no identifica una URL, una condición de tráfico ni una infracción técnica concreta. La [guía de AdSense sobre contenido y experiencia](https://support.google.com/adsense/answer/10015918?hl=es) pide contenido original con valor sustancial y una experiencia que invite a volver. La [guía de Google Search sobre contenido útil](https://developers.google.com/search/docs/fundamentals/creating-helpful-content?hl=es) sugiere demostrar experiencia directa y ofrecer información o análisis originales.

1. Exportación general de tres meses revisada el 2026-12-21. Registra 17 clics y 2.045 impresiones. VÉRIFICA concentra 12 clics. Los últimos 28 días registran 2 clics y 340 impresiones frente a 6 y 712 en los 28 anteriores. Para determinar qué pasó en VÉRIFICA durante la caída, seguir su URL exacta en la pestaña Páginas.
2. Consultar **Inspección de URLs** para la guía VÉRIFICA y registrar la fecha de último rastreo. La última exportación disponible termina el 2026-10-18 y precede al estudio. Pedir otro rastreo repetidamente no aporta datos.
3. Decidir el siguiente cambio editorial según la demanda observada y el tipo de evidencia propia disponible. Para una guía que recibe impresiones y pocos clics, revisar sus consultas antes de cambiar su título. Para una guía que recibe visitas, priorizar una tarea que el lector pueda completar y verificar en la página.
4. Revisar la versión desplegada y el estado actual en AdSense antes de decidir otro envío. Google no publica un número de artículos, visitas o días que garantice la aprobación. Se retira el plazo interno fijo de 14 días.

Registrar la fecha y el resultado de cualquier futura revisión en `PROJECT_CONTEXT.md`.
