# Paradise Nursery

Aplicación de tienda de plantas desarrollada con React, Redux Toolkit y Vite. Incluye página de inicio, catálogo de productos y carrito de compras.

## Funcionalidad

- 18 plantas distintas distribuidas en tres categorías, con seis plantas por categoría.
- Fotografías, nombres, descripciones y precios en dólares estadounidenses (USD).
- Botón para añadir productos al carrito, que se desactiva mientras el producto esté incluido.
- Navegación entre Inicio, Plantas y Carrito, con un contador del total de unidades.
- Carrito con precio unitario, cantidad, subtotal por producto y coste total.
- Controles para aumentar, disminuir y eliminar productos.
- Al disminuir una cantidad de uno a cero, se elimina el producto.
- Botón para continuar comprando y pago de demostración con el mensaje «Próximamente».
- Diseño adaptable y etiquetas accesibles.

## Abrir la aplicación compilada

El archivo `docs/index.html` contiene la aplicación completa con estilos, lógica e imágenes incluidos. Se puede abrir en un navegador.

## Ejecutar el código fuente

Requisitos: Node.js y npm.

Abrir una terminal dentro de la carpeta del proyecto y ejecutar:

```sh
npm ci
npm run dev
```

Abrir la dirección local que muestre la terminal.

Para compilar y previsualizar:

```sh
npm run build
npm run preview
```

## Estructura

- `src/App.jsx`: navegación y página de inicio.
- `src/AboutUs.jsx`: presentación de la empresa.
- `src/ProductList.jsx`: catálogo y barra de navegación.
- `src/CartItem.jsx`: carrito y controles de cantidad.
- `src/CartSlice.jsx`: estado, acciones y selectores de Redux.
- `src/store.js` y `src/main.jsx`: configuración y conexión de Redux.
- `src/plants.js`: datos de las 18 plantas.
- `src/plantImages.json`: fotografías incluidas en el proyecto.
- `src/*.css`: estilos.
- `tests/cart.test.mjs`: pruebas de carrito y catálogo.
- `scripts/package.mjs`: genera la aplicación autónoma en `docs/index.html` después de compilar.

## Comprobaciones

```sh
npm test
npm run lint
npm run build
```

Las pruebas cubren altas, cantidades, eliminación, importes, valores inválidos y catálogo. El carrito conserva los productos al cambiar de página y se reinicia al recargar el navegador.

## Licencia y recursos

Proyecto basado en la plantilla e-plantShopping de IBM Skills Network, bajo licencia Apache-2.0. La licencia se incluye en `LICENSE` y las fuentes de las fotografías en `IMAGE_CREDITS.md`.
