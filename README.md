# Korsé · Acorseta tus gastos y llega a tu meta de ahorro

App web instalable (PWA) para controlar gastos, separar lo **familiar** de lo **personal** y seguir tu meta de ahorro.
Funciona en el celular y la compu, y **todos tus datos quedan en tu dispositivo** (no hay servidor ni cuentas).

## Qué incluye
- **Leer recibos:** sacás una foto, Korsé lee monto, fecha, comercio y medio de pago, y sugiere la categoría. Siempre revisás antes de guardar.
- **Familiar y Personal separados:** cada gasto va a uno de los dos, con su propio presupuesto y sus categorías. Podés poner tu porcentaje del hogar (por ejemplo 60%) y el ahorro se calcula con tu parte.
- **Corsé del mes:** un dibujo que se "ajusta" a medida que usás tu presupuesto variable.
- **Tarjetas de crédito y cuotas:** cargás tus tarjetas con el **día de cierre** y el **día de vencimiento**. Cada compra entra en el resumen que corresponde (hasta el cierre, en ese resumen; después, en el siguiente) y cada cuota cae en el mes en que se paga. El Resumen muestra los **próximos vencimientos** de cada tarjeta. En Ajustes elegís si contar las compras en el mes en que se pagan o en el que las hacés.
- **Importar el resumen de la tarjeta en PDF:** subís el PDF del banco (Visa y Mastercard de Banco Ciudad, Provincia, BBVA, Galicia, Santander, Nación y otros) y Korsé lee los consumos, las cuotas y las bonificaciones en tu dispositivo. Vos revisás, asignás cada uno a Familiar o Personal y lo importás. Respeta las fechas exactas de cierre y vencimiento del resumen, verifica que la suma coincida con el saldo y avisa si algo ya estaba cargado.
- **Presupuesto con semáforo**, ingresos del mes, meta de ahorro en dólares con proyección, categorías propias, deshacer al borrar, respaldo y exportación a CSV.

## Cómo publicarla en GitHub Pages
1. En tu repositorio, subí **todos los archivos de esta carpeta a la raíz** (incluidas las carpetas `fonts` y `vendor`). Si usás la versión anterior, reemplazalos.
2. Entrá a **Settings → Pages**, elegí **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guardá.
3. A los pocos minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/`.
4. En el celular, abrí el link y elegí **Agregar a la pantalla de inicio** (Android: menú ⋮ → "Instalar app"; iPhone: Compartir → "Agregar a inicio").

> Si el repositorio es público, el código lo ve cualquiera. Tus gastos no: viven solo en tu dispositivo.

## Cuando subas cambios
Abrí `sw.js` y cambiá `const VERSION = 'korse-v5'` por `'korse-v5'` (y así sucesivamente) (y así sucesivamente) cada vez que subas cambios, para que los celulares reciban la versión nueva.

## Lectura de recibos: lo que tenés que saber
- La primera vez descarga el lector de texto (unos 10 MB), así que **necesita internet**. Después el navegador suele guardarlo.
- La foto se procesa en tu dispositivo: no se envía a ningún servicio de IA.
- La precisión depende de la foto (luz, recibo plano, sin sombras). Los tickets térmicos gastados fallan más. Por eso Korsé muestra los otros montos que vio, para corregir con un toque.
- Si el recibo dice "3 cuotas" o similar, también completa la cantidad de cuotas.
- Si no hay internet o no lo puede leer, guarda la foto y completás los datos a mano.

## Privacidad y respaldo
- Los datos y las fotos de recibos están en el navegador de este dispositivo. Si borrás los datos del navegador, se pierden.
- Descargá un **respaldo completo** desde Ajustes de vez en cuando. Sirve para pasar tus datos a otro celular.

## Archivos
`index.html` (la app) · `receipt.js` (lector de recibos) · `cards.js` (cierre, vencimiento y cuotas) · `statement.js` y `vendor/` (lectura de resúmenes PDF) · `sw.js` (funciona sin conexión) · `manifest.webmanifest` e íconos (instalación) · `fonts/` (tipografías DM Sans y Cardo, licencia OFL).

## Resúmenes de tarjeta en PDF
- El lector reconoce fechas con guiones, puntos o barras (por ejemplo, `04-09-26`) y fechas bancarias abreviadas con punto (por ejemplo, `09 dic. 26`). También identifica cierre y vencimiento actual y próximos.
- Funciona con PDF que tienen texto (los que descargás del home banking). Los escaneados o fotos no se pueden leer, y los que tienen contraseña la piden.
- Por ahora entiende los resúmenes **Visa de Banco Provincia y Banco Ciudad**. Otros bancos o Mastercard pueden necesitar un ajuste: con un PDF de ejemplo se suman.
- Los consumos importados se cuentan en el mes en que vence ese resumen.
