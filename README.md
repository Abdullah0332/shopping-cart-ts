# shopping-cart-ts

A shopping cart in React and TypeScript. It loads products from the public Fake Store API and keeps the cart in component state.

## Features

- Product grid with image, description and price
- Cart drawer with an item count badge
- Increase or decrease the quantity of an item; it is removed when the quantity reaches zero
- Total per item and for the whole cart
- Loading bar and error message for the product request

## Built with

- React with TypeScript (Create React App)
- React Query
- Material-UI
- styled-components

## Project structure

- `src/App.tsx`: product query and cart state
- `src/Api/`: request to the Fake Store API
- `src/Item/`: product card
- `src/Cart/`, `src/CartItem/`: cart drawer and its rows
- `src/Types/`: cart item type

## Getting started

```bash
npm install
npm run dev
```

The development server uses http://localhost:3000 by default.

`npm start` serves an existing production build with the `serve` package, which is not listed in `package.json`. To use it:

```bash
npm install -g serve
npm run build
npm start
```

## Status and limitations

- Learning project from 2021. It uses older library versions and may need an older Node.js release.
- The cart is not saved, so it is empty after a reload. There is no checkout.
- The product list depends on https://fakestoreapi.com being available.
