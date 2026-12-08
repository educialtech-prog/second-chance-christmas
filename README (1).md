# SECOND CHANCE CHRISTMAS
TPV escolar de segunda mano para un único móvil. Inventario inicialmente vacío. No requiere cuentas de alumnos ni base de datos externa.

## Publicación en GitHub Pages
1. En https://github.com/new crea un repositorio público llamado `second-chance-christmas`.
2. En el repositorio pulsa Add file > Upload files. Sube `index.html` y `README.md` (no el ZIP). Pulsa Commit changes.
3. En Settings > Pages, selecciona Deploy from a branch, rama main y carpeta /(root). Guarda.
4. Abre la dirección HTTPS que muestra Pages: `https://TU-USUARIO.github.io/second-chance-christmas/`.
5. En el móvil de caja, abre la web en Safari o Chrome y autoriza la cámara cuando se solicite. Usa siempre el mismo navegador y la misma dirección.

## Antes del mercadillo
- Registra una prenda de prueba, genera su QR, imprímelo o muéstralo en otra pantalla, escanéalo y realiza una venta de prueba. Anúlala y elimina los datos de prueba empezando con un navegador limpio antes de registrar prendas reales.
- Crea cada prenda por separado; el precio puede ser cualquier cantidad de 1,00 a 2,00 €. Cada QR contiene un identificador único, no el precio.
- Imprime las etiquetas en A4 desde Etiquetas QR. Si imprimes desde otro dispositivo, descarga una copia JSON en el móvil, restáurala en el ordenador solo para imprimir y continúa trabajando únicamente en el móvil. Los datos no se sincronizan.
- Guarda una copia de seguridad JSON antes del evento y periódicamente durante él. El CSV sirve para analizar ventas, no para restaurar datos.
- Introduce el fondo de caja y el objetivo del desayuno (por defecto 100 €), y los gastos si los hay.

## Durante la venta
Escanea cada prenda, introduce el dinero entregado, confirma el cobro y devuelve el cambio. La prenda pasa a vendida. También se puede introducir el código o seleccionar la prenda sin cámara. Una anulación devuelve todas las prendas de la venta al inventario; debe acompañarse de la devolución real del dinero.

## Cierre
Cuenta el efectivo y compáralo con fondo inicial + ventas válidas. Si se ha retirado dinero para gastos, ajusta la conciliación manualmente. Beneficio disponible = recaudación menos gastos. Exporta CSV y JSON.

## Límites
Datos guardados únicamente en localStorage del navegador; no modo incógnito, no borrar datos, no usar varias pestañas o dispositivos para vender. El generador QR y lector se cargan desde CDN por Internet. La cámara requiere HTTPS y permisos. Sin IVA automático ni pagos electrónicos. No se recogen datos personales. No es un sistema fiscal de facturación. No se ha publicado ni probado físicamente la cámara.

## Versión 2.0: fotografías
- En Crear prenda, haz una foto o elige una de la galería. Guarda la prenda. En Inventario puedes editarla, quitar la foto o ampliarla tocando la miniatura. La cesta muestra las fotos. En Etiquetas QR marca Incluir fotografía si lo deseas.
- Las fotos JPEG se comprimen a un máximo de 24.000 caracteres por prenda. La capacidad del almacenamiento local depende del navegador; no es ilimitada. Si se agota, guarda una copia y registra prendas sin foto. El respaldo JSON incluye las imágenes; el CSV no.
- Para actualizar la versión anterior, guarda primero una copia JSON y sustituye index.html en el mismo repositorio y ruta. Se conserva la clave de almacenamiento y se admiten prendas anteriores sin foto. No cambies de navegador ni de dirección.
- No se ha probado la cámara ni la impresión en un teléfono real.
