# Contexto del proyecto

Última actualización: 2026-12-30

## Objetivo actual

Replantear el modelo de ingresos de TopiApps. Priorizar una primera venta directa y usarla para validar qué herramienta propia merece inversión.

## Estado actual

- El 2026-12-21 el usuario informó otro rechazo por “Contenido de poco valor”. El mensaje no identifica una URL o una causa específica.
- El usuario pidió cambiar el foco del proyecto y autorizó publicar la portada, la guía de Excel, las descargas y la opción de cotizar. Se busca la primera venta directa y se mantiene AdSense como opción complementaria.
- El cambio reúne siete guías, once descargas y tres herramientas locales. Incluye la prueba VÉRIFICA del 2026-10-22, su última revisión editorial y la nueva guía práctica de pedidos y pagos. La primera venta y la aprobación de AdSense siguen pendientes.
- No se detectó un problema de acceso en las siete rutas públicas consultadas. No se ha verificado el rastreo actual de Google ni el estado actual de AdSense, ads.txt y consentimiento dentro de la cuenta.
- La exportación del 2026-12-21 cubre 91 días, del 2026-09-20 al 2026-12-19, para búsqueda web sin filtro adicional. Registró 17 clics, 2.045 impresiones, CTR 0,83 % y posición media ponderada aproximada 9,05. Los 28 días más recientes (2026-11-22 a 2026-12-19) tuvieron 2 clics y 340 impresiones, frente a 6 y 712 en los 28 días inmediatamente anteriores y 8 y 804 en la línea base histórica del 2026-09-21 al 2026-10-18. La caída reciente es clara en impresiones y la muestra de clics es pequeña.
- VÉRIFICA aportó 12 de los 17 clics y 1.522 impresiones en su URL canónica (CTR 0,79 %, posición 7,08). La portada tuvo 3 clics y 56 impresiones. Datos registró 1 clic y 199 impresiones (posición 6,4), y Costos 1 clic y 118 impresiones. La tabla de Consultas muestra 1 de los 17 clics y 186 impresiones. Las variantes visibles “verifica las respuestas” y “verificar respuesta” suman 38 impresiones sin clics en la propiedad. Los datos de URL y consultas vienen en pestañas independientes.
- El informe de Cobertura que termina el 2026-10-11 registró 13 URLs indexadas y 25 excluidas. Las exclusiones de interés revisadas eran artículos retirados, un CSV y páginas auxiliares, sin evidencia de que una guía activa estuviera excluida por calidad. Search Console confirmó rastreo de evaluación, costos y datos tras el despliegue del 2026-09-21.
- El repositorio estaba limpio al empezar. `main` y su referencia local de `origin/main` apuntaban a `204fd0c`, que contiene la biblioteca. El commit `e72d780` contiene la prueba de asistentes. Remoto `https://github.com/ssebastiian/myhome.git`.

- El 2026-12-30 el usuario volvió a pedir ayuda para lograr la aprobación de AdSense y dijo que lo han rechazado unas 20 veces. Se hizo un diagnóstico sin modificar el sitio. No hay bloqueo técnico público visible: `ads.txt`, robots, sitemap, `www` y artículos retirados (404) responden bien. Hipótesis principal, no confirmada por Google: biblioteca pequeña y mezclada (6 guías de IA y 1 de Excel), ninguna imagen o captura en el contenido, y una guía llamada “Laboratorio” que declara no haber ejecutado su fórmula. El usuario aprobó empezar por el laboratorio y una guía de inventario. Su meta es monetizar el sitio y dice no tener material propio; la idea anterior vino de otro asistente. Se mantiene la recomendación de no reenviar todavía y crecer en Excel para negocios pequeños.
- El 2026-12-30 el usuario autorizó subir a `main` la guía de inventario y el laboratorio reescrito (8 guías y 13 descargas). No confirmó haber abierto las plantillas en Excel. Publicado en `ace85a9` y verificado en producción.
- El 2026-12-30 el usuario autorizó publicar la guía `flujo-de-caja-en-excel` con `downloads/flujo-de-caja-semanal.xlsx` (13 semanas, 300 movimientos, simulación de retraso en cobros). Sitio publicado: 9 guías y 14 descargas. No confirmó la prueba en Excel. Commit `ec18795`.
- El 2026-12-30 el usuario autorizó publicar la guía `cuentas-por-cobrar-en-excel` con `downloads/cuentas-por-cobrar.xlsx` (200 facturas, 400 abonos, 40 clientes). Sitio publicado: 10 guías y 15 descargas (commit `2bac5ce`). No confirmó la prueba en Excel.
- El 2026-12-30 el usuario autorizó publicar la guía `cierre-de-caja-en-excel` con `downloads/cierre-de-caja.xlsx` (100 cierres). Sitio publicado: 11 guías y 16 descargas (commit `41f2436`). No confirmó la prueba en Excel.
- El 2026-12-30 el usuario informó que ya solicitó la indexación de las guías indicadas. No repetirla. Falta comprobar en Search Console si quedaron indexadas.
- El 2026-12-30 el usuario autorizó publicar la guía `precio-de-venta-y-margen-en-excel` con `downloads/precio-de-venta-y-margen.xlsx` (200 productos). Sitio publicado: 12 guías y 17 descargas. No confirmó la prueba en Excel ni la indexación de esta guía.
- Tras desplegar, las URLs nuevas pueden dar 404 de forma temporal durante unos minutos aunque respondan 200 con un parámetro. Causa no confirmada. Repetir la comprobación de la URL limpia antes de darla por buena.

## Trabajo completado

- Se sustituyó el catálogo genérico por guías enfocadas en decisiones, calculadoras y plantillas. El sitio ya tiene autoría, política editorial, páginas legales, navegación interna, sitemap y redirecciones canónicas.
- Se documentaron 15 escenarios de las tres herramientas con entradas, resultados esperados, resultados observados y límites.
- En VÉRIFICA se contrastaron tres primeras respuestas con documentación primaria usando 13 criterios equivalentes por asistente. Hubo 29 confirmaciones, 9 correcciones y 1 dato no verificado. Gemini obtuvo 5/7/1, Claude 11/2/0 y ChatGPT 13/0/0. Hubo una sola ejecución por asistente. No se confirmaron sus modelos y planes exactos ni el modo de búsqueda de Claude y ChatGPT. Gemini tuvo la búsqueda desactivada. Los resultados no permiten un ranking general.
- El 2026-12-21 se comprobó directamente que ya están publicados el estudio, la matriz editorial de la biblioteca y el CSV de 39 registros. La búsqueda web devolvió una copia anterior y no se utilizó para inferir el estado del servidor o de Search Console.
- Se enlazó el estudio desde la portada y el inicio de la guía. El análisis ahora presenta las nueve correcciones y la comprobación abierta con identificadores del CSV, fuentes y orden de revisión según impacto. Se aclaró que el CSV contiene 39 comprobaciones de distintos estados. Se actualizaron fechas editoriales y checklist.
- Se analizó la exportación de diciembre. El fragmento `#prueba-real` recibió 6 impresiones y 0 clics en el periodo. Esto indica que apareció en resultados, pero no informa la fecha de último rastreo ni permite atribuir el cambio de tráfico al estudio. El informe termina el 2026-12-19, antes de la mejora local del 2026-12-21.
- Se revisaron las herramientas, plantillas y guías existentes para explorar un giro hacia utilidades de trabajo en español. Como primera hipótesis se propuso comparar un CSV de ventas con otro de pagos por referencia, detectar faltantes, diferencias y referencias duplicadas, y descargar un resultado. El piloto podría ejecutarse en el navegador con datos de ejemplo y probar si hay interés por guardar configuraciones o repetir la tarea en lote. Aún no se validó este problema con usuarios ni se aprobó un cambio en el sitio.
- Ante la petición de elegir una sola opción de monetización, se recomendó vender primero la configuración de una hoja reutilizable para comparar un archivo de pedidos con un archivo de pagos. Audiencia inicial: tiendas pequeñas que ya exportan ambos archivos y hacen el cruce manualmente. Entregable: plantilla adaptada a dos formatos y un reporte de coincidencias, pendientes, montos distintos y referencias duplicadas. Cotizar por implementación tras revisar nombres de columnas o una muestra ficticia.
- Se implementó el cambio con una plantilla de Excel sin macros, dos CSV ficticios, instrucciones de importación, resultados esperados y una cotización por correo. La portada muestra un extracto del resultado. Biblioteca, Recursos y Contacto enlazan la guía. El sitemap incluye su URL canónica y el paquete de publicación excluye documentación interna y pruebas.
- Se publicó el cambio desde `main` en el commit `a3ad673`. La portada y la guía se verificaron en producción. Al comprobar el HTML servido se identificó Cloudflare Web Analytics inyectado por la plataforma y se actualizó la política de privacidad.

- El 2026-12-30 se creó la guía `control-de-inventario-en-excel` con plantilla (100 productos, 500 movimientos) y se reescribió `ia-para-excel-y-hojas-de-calculo`, sin cambiar su URL, como ejemplo de SUMAR.SI.CONJUNTO con 12 casos calculados. Ambas incluyen imágenes. Se corrigió un desborde móvil (792 px en pantalla de 390) que también afectaba a la guía publicada de pedidos y pagos.

## Decisiones y restricciones

- Priorizar experiencia propia, descargas verificables y utilidad para el lector. Evitar textos de relleno, tráfico comprado y pruebas inventadas.
- El nuevo rechazo no permite identificar su causa. Search Console mide visibilidad y clics en Búsqueda, por lo que se usará para seleccionar la siguiente mejora editorial. Se retiró el plazo interno fijo de 14 días. Google no publica una cifra de visitas, artículos o días que garantice aprobación.
- Mantener el cargador publicitario en once guías (todas salvo la que incluye cotización) y la metaetiqueta de verificación en la portada. `ads.txt` público coincide con el identificador configurado. El estado del panel de AdSense y el mensaje de consentimiento requieren verificación en la cuenta.
- No restaurar artículos retirados ni redirigirlos a páginas genéricas. No repetir solicitudes de indexación de VÉRIFICA, ya solicitada el 2026-10-22 según el usuario.
- El usuario autorizó publicar el nuevo enfoque. Una nueva solicitud de AdSense sigue siendo una acción separada y requiere comprobar el sitio publicado y el estado de la cuenta.
- La medición de rendimiento de Cloudflare está activa en la portada y la guía pública. El código fuente no agrega otro rastreador para las solicitudes de cotización. Para medir ventas, registrar cotizaciones recibidas y aceptadas.
- Evaluar el nuevo foco con personas que ya hagan la tarea. La prueba debe observar si pueden completarla, si la repiten y si muestran interés en pagar por una función específica. Los datos de Search Console no demuestran demanda para el producto propuesto.
- Usar la aceptación de un piloto pagado como primera señal comercial. La repetición del mismo problema en varios clientes justificaría estudiar una herramienta autoservicio. El volumen orgánico de diciembre no justifica centrar el plan comercial en publicidad.
- La idea de Excel y CSV puede incorporar AdSense si el sitio pasa la revisión. Para mantener esa opción, plantear una guía pública que resuelva el cruce de principio a fin, con archivos ficticios, explicación del resultado y una plantilla funcional. Si se aprueba, considerar anuncios en páginas con contenido original sustancial y mantener la cotización y las pantallas de descarga sin anuncios como decisión de diseño. La venta de la configuración es una fuente de ingresos independiente.

## Archivos importantes

- `index.html` y `articles/como-verificar-respuestas-de-ia-metodo-practico.html` — acceso directo a la investigación, hallazgos y fuentes.
- `sitemap.xml` — fecha de modificación de esas dos URLs.
- `articles/cruzar-pedidos-y-pagos-en-excel.html` — guía y cotización iniciada por el lector mediante correo a `contacto@topiapps.com`.
- `downloads/conciliar-pedidos-y-pagos.xlsx`, `downloads/pedidos-ejemplo.csv` y `downloads/pagos-ejemplo.csv` — plantilla que compara hasta 200 filas por hoja y ejemplo reproducible.
- `pages/articles.html` — biblioteca de doce guías con matriz de evidencia.
- `articles/control-de-inventario-en-excel.html`, `downloads/control-inventario.xlsx` y `downloads/laboratorio-formulas-resuelto.xlsx` — trabajo del 2026-12-30.
- `downloads/resultados-prueba-verifica-asistentes-2026-10-22.csv` — 39 comprobaciones históricas.
- `downloads/registro-pruebas-herramientas-locales.csv` y `tests/main.test.js` — escenarios funcionales y comprobaciones estructurales.
- `ADSENSE_REVIEW_CHECKLIST.md` — estado de las comprobaciones y datos pendientes.
- Exportaciones de Search Console en Descargas — la de rendimiento sin sufijos del 2026-10-20 y la del 2026-09-21 sirven de referencia. Las dos con sufijo del 2026-10-20 contienen un filtro de Consulta incorrecto y no se deben usar.
- `/Users/sebastian.carrillo/Downloads/topiapps.com-Performance-on-Search-2026-12-21.xlsx` — exportación válida de tres meses para totales, tendencia y selección editorial.

## Verificaciones

- 2026-12-30: precio y margen se recalculó en LibreOffice con siete escenarios; cierre de caja se recalculó en LibreOffice con cinco escenarios; cuentas por cobrar se recalculó en LibreOffice con seis escenarios; flujo de caja se recalculó en LibreOffice con siete escenarios y saldos calculados aparte; las otras dos plantillas nuevas se recalcularon en LibreOffice 25.8.7 (caso base, corregido, vacío, capacidad máxima, códigos repetidos y siete filas inválidas) con los resultados esperados. Pasaron las 16 pruebas del sitio y el sitemap. Seis páginas miden 390 px en móvil, sin desborde. No se probó en Excel de escritorio ni Google Sheets; las guías lo declaran.
- Se confirmó que la cotización usa el correo general ya publicado en Contacto. No se envió un mensaje de prueba. La demostración usa archivos ficticios.
- La vista previa HTTP devolvió 200 para portada, guía, Excel y los dos CSV. El navegador no estuvo disponible para comprobar el diseño web visualmente. Pasaron las 16 pruebas del sitio, JavaScript, sitemap y `git diff --check`. Tidy no encontró errores y solo advirtió sobre los elementos vacíos del menú existentes.
- Producción devolvió 200 para la portada, la guía, el sitemap y las tres descargas. Las descargas y el sitemap coincidieron byte a byte con `a3ad673`. El HTML de portada y guía coincide tras descontar la inserción de Cloudflare Web Analytics. Se verificó el destinatario y asunto de cotización y la ausencia del cargador de AdSense de la guía.
- Se reabrió y recalculó la plantilla con Artifact Tool. Los casos validados incluyen diferencia de −9,90, importe cero, monto omitido o inválido, pedidos y pagos huérfanos, referencias repetidas, ceros iniciales y caracteres especiales. Pasaron las comprobaciones de estilo, fórmulas y estructura. Se inspeccionó una vista previa de ambas hojas. Queda pendiente una prueba en Excel de escritorio.
- Producción respondió HTTP 200 en portada, biblioteca, VÉRIFICA, CSV, `ads.txt`, `robots.txt` y sitemap. Los siete archivos coincidían byte a byte con el repositorio antes de los cambios del 2026-12-21. El CSV público tenía 39 filas de datos y 12 columnas.
- Se consultaron las políticas vigentes de Editores de Google, la guía de AdSense sobre experiencia y originalidad, la política sobre inventario de poco valor y la guía de Search sobre contenido útil.
- Para el enfoque Excel/CSV, se revisaron la guía sobre sitios que aún no pueden mostrar anuncios y las políticas sobre inventario sin contenido editorial e interferencia con botones de descarga.
- Se verificaron las pruebas locales, el JavaScript, el sitemap y los cambios antes de la entrega. No hubo navegador integrado disponible para una comprobación visual.
- Se inspeccionaron Filtros, Gráfico, Páginas, Consultas y Dispositivos en la exportación de diciembre. Las sumas de Dispositivos coinciden con Gráfico (17 clics y 2.045 impresiones) y los clics de Páginas también suman 17. El CTR se calculó a partir de clics e impresiones.

## Pendientes o bloqueos

- Consultar la fecha de último rastreo de VÉRIFICA. Para seguir el rendimiento de la guía, filtrar por Página con URL exacta y comparar dos ventanas consecutivas de 28 días. Revisar Consultas con ese filtro antes de decidir ajustes orientados a búsquedas concretas.
- Validar lectura en móvil y escritorio cuando haya navegador disponible y confirmar recepción del primer correo real de cotización.
- Confirmar aplicación del mensaje de consentimiento y estado de ads.txt dentro de AdSense. La auditoría pública no puede verificar los estados internos de la cuenta.

## Próximo paso recomendado

El usuario solicita la indexación de la guía de precios y abre las seis plantillas nuevas en Excel; esa prueba sigue pendiente. Al confirmarla, actualizar la nota “Aún no se ha probado en Excel” de cada guía. Hacia el 2027-01-06, comprobar en Search Console si las guías nuevas están indexadas y revisar el estado de la cuenta antes de decidir otro envío a AdSense. Ya hay siete guías de Excel; conviene probar y medir antes de añadir más.
