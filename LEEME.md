# Retiros Belén (app del celular del negocio)

Aplicación para el **celular del negocio**. Solo sirve para confirmar los retiros de dinero de la caja
(pagos a proveedores) con una foto de la boleta o comprobante.

- Dirección: https://jordanloaiza87-coder.github.io/retiros-belen/
- Cuenta: `celular@belen.cl` (ninguna otra cuenta puede entrar).
- Para dejarla como aplicación: abrir la dirección en el celular y, en el menú del navegador, tocar **Agregar a pantalla de inicio** (o **Instalar aplicación**).

## Cómo funciona

1. En la caja (programa *Caja Belén*, repositorio `punto-de-venta-belen`) la cajera anota el retiro.
2. El retiro aparece aquí en **Esperando foto**. Se toca **Sacar foto de la boleta**, se revisa y se toca **Enviar y confirmar**.
3. Recién al confirmarse, el monto se descuenta del efectivo de la caja. La jefa ve la foto en su panel.

## Modo demostración

Agregar `?demo` al final de la dirección. Usa los retiros anotados en la caja demo del mismo navegador.

## Notas técnicas

- Usa la misma base de datos Firebase (`panaderia-belen`) que la caja y el catálogo.
  Las reglas de seguridad están en el repositorio de la caja (`firestore.rules`).
- `js/datos.js`, `js/config.js`, `js/util.js`, `js/splash.js` y los estilos son copias de los de la caja:
  si se cambian allá, hay que copiarlos también aquí.
- Al cambiar cualquier archivo, subir el número `?v=N` en `index.html` para que el celular descargue la versión nueva.
