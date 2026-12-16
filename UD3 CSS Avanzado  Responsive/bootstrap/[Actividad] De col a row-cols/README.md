# Práctica: de col a row-cols

## 1. Clases de breakpoint en el paso 1 y en el paso 2
En el paso 1 escribí `col-md-6 col-lg-4` en las 6 columnas (6 veces en total). En el paso 2 solo puse `row-cols-md-2` y `row-cols-lg-3` en la fila (1 sitio), porque lo que pones en la `row` aplica a todas sus columnas.

## 2. Ventaja de row-cols con 30 elementos
Te ahorras repetir las clases en cada uno de los 30 elementos: lo controlas todo desde la fila y las columnas se quedan simplemente con `col`. Si luego añades o quitas tarjetas, no tienes que tocar cada columna.

## 3. ¿Qué pasa si pones col-12 en una sola columna con row-cols?
Esa columna ocupa todo el ancho (las 12 columnas) y las demás se van acomodando debajo. Pasa porque las clases en una `col` mandan sobre ese elemento en concreto y `col-12` lo estira a todo el ancho disponible, mientras que `row-cols-*` marca la regla general para el resto de `col`.

## 4. ¿Cuándo conviene usar col-* en cada columna?
Cuando necesitas que las columnas no midan todas igual o tengan un comportamiento distinto dentro de la fila. Por ejemplo, una barra lateral estrecha y un contenido principal más ancho, o una tarjeta principal que ocupe más espacio que las demás.