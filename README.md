# React TypeScript Shopping Cart Website

<p>
  <a href="https://github.com/drylikov/TypeScript_React_Shopping_Cart/actions/workflows/ci.yml">
    <img src="https://github.com/drylikov/TypeScript_React_Shopping_Cart/actions/workflows/ci.yml/badge.svg?branch=drylikov" alt="CI" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" />
  </a>
  <a href="https://react.dev/">
    <img src="https://img.shields.io/badge/React-18.2-61DAFB.svg?logo=react&logoColor=black" alt="React: 18.2" />
  </a>
  <a href="https://www.typescriptlang.org/">
    <img src="https://img.shields.io/badge/TypeScript-5.0-3178C6.svg?logo=typescript&logoColor=white" alt="TypeScript: 5.0" />
  </a>
  <a href="https://vitejs.dev/">
    <img src="https://img.shields.io/badge/Vite-4.4-646CFF.svg?logo=vite&logoColor=white" alt="Vite: 4.4" />
  </a>
</p>

## Table of Contents

- [Introduction](#intro)
- [Installation](#installation)
- [Utilities](#utilities)
- [Data](#data)
- [Hooks](#hooks)
- [Context](#context)
- [Components](#components)
- [Pages](#pages)
- [The End](#end)
- [License](#license)

## Intro

This project was inspired by Web Dev Simplified on YouTube. It is a shopping cart web app that demonstrates core React and TypeScript features and is great for beginners learning them. It uses client-side routing via `BrowserRouter` from `react-router-dom`, a custom `useLocalStorage` hook, and React Context for cart state management.

## Installation

You need [Node.js](https://nodejs.org/en/download) installed.

Clone the repository, install dependencies, and start the dev server:

```bash
npm install
npm run dev
```

To create a similar project from scratch with Vite:

```bash
npm create vite@latest .
```

Select **React** as the framework and **TypeScript** (or **TypeScript + SWC**) as the variant, then install the required packages:

```bash
npm install react-router-dom bootstrap react-bootstrap
```

To build for production:

```bash
npm run build
```

## Utilities

### Currency Formatter (`src/utilities/formatCurrency.ts`)

Initializes a `Intl.NumberFormat` instance using the viewer's locale with USD currency:

```ts
const CURRENCY_FORMATTER = new Intl.NumberFormat(undefined, {
  currency: "USD",
  style: "currency",
})

export function formatCurrency(number: number) {
  return CURRENCY_FORMATTER.format(number)
}
```

## Data

Inside `src/data/` there is a single JSON file (`items.json`) containing an array of 6 product objects. Each item has an `id`, `name`, `price`, and `imgUrl`:

```json
[
  {
    "id": 1,
    "name": "Book",
    "price": 10.99,
    "imgUrl": "/imgs/book.jpg"
  },
  {
    "id": 2,
    "name": "Computer",
    "price": 1199,
    "imgUrl": "/imgs/computer.jpg"
  }
]
```

## Hooks

### `useLocalStorage` (`src/hooks/useLocalStorage.ts`)

A generic hook that persists state in `localStorage`. It accepts:

- **`key`**: A string identifier in `localStorage`.
- **`initialValue`**: A static value or lazy initializer function used when no stored value exists.

```ts
import { useEffect, useState } from "react"

export function useLocalStorage<T>(key: string, initialValue: T | (() => T)) {
  const [value, setValue] = useState<T>(() => {
    const jsonValue = localStorage.getItem(key)
    if (jsonValue !== null) return JSON.parse(jsonValue)

    if (typeof initialValue === "function") return (initialValue as () => T)()
    return initialValue
  })

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value))
  }, [key, value])

  return [value, setValue] as [typeof value, typeof setValue]
}
```

## Context

Inside `src/context/` there is a single file: `shoppingCartContext.tsx`.

### Using React Context

1. **Create a context** with `React.createContext()` or `createContext()`.
2. **Provide context** by wrapping the component tree with `Context.Provider` and passing shared values.
3. **Access context** in child components using the `useContext()` hook.

### Shopping Cart Context Types

```tsx
type CartItem = {
  id: number
  quantity: number
}

type ShoppingCartContext = {
  openCart: () => void
  closeCart: () => void
  getItemQuantity: (id: number) => number
  increaseCartQuantity: (id: number) => void
  decreaseCartQuantity: (id: number) => void
  removeFromCart: (id: number) => void
  cartQuantity: number
  cartItems: CartItem[]
}

const ShoppingCartContext = createContext({} as ShoppingCartContext)
```

### `useShoppingCart` & `ShoppingCartProvider`

- **`useShoppingCart()`** returns `useContext(ShoppingCartContext)`.
- **`ShoppingCartProvider`** manages `isOpen` state, persists `cartItems` via `useLocalStorage("shopping-cart", [])`, computes `cartQuantity`, and exposes `openCart`, `closeCart`, `getItemQuantity`, `increaseCartQuantity`, `decreaseCartQuantity`, and `removeFromCart`.

```tsx
return (
  <ShoppingCartContext.Provider
    value={{
      getItemQuantity,
      increaseCartQuantity,
      decreaseCartQuantity,
      removeFromCart,
      openCart,
      closeCart,
      cartItems,
      cartQuantity,
    }}
  >
    {children}
    <ShoppingCart isOpen={isOpen} />
  </ShoppingCartContext.Provider>
)
```

## Components

- **`Navbar.tsx`**: Uses React Bootstrap `Navbar` (aliased as `NavbarBs`), `NavLink` from `react-router-dom` for `/`, `/store`, and `/about`, and displays the cart button with a badge when `cartQuantity > 0`.
- **`CartItem.tsx`**: Renders a single item inside the cart sidebar (`Stack`, thumbnail image, name, quantity, formatted price, and remove button).
- **`ShoppingCart.tsx`**: Renders the cart sidebar using React Bootstrap `Offcanvas`, lists all `CartItem`s, and calculates the total price.
- **`StoreItem.tsx`**: Renders each product `Card` with image, formatted price, and either **+ Add To Cart** or **`-` / quantity / `+` / Remove** controls.

## Pages

- **`Home.tsx` & `About.tsx`**: Simple static pages.
- **`Store.tsx`**: Maps `src/data/items.json` into a responsive Bootstrap grid:

```tsx
<Row md={2} xs={1} lg={3} className="g-3">
  {storeItems.map(item => (
    <Col key={item.id}>
      <StoreItem {...item} />
    </Col>
  ))}
</Row>
```

`xs={1}` renders 1 column on small screens, `md={2}` renders 2 columns on medium screens, and `lg={3}` renders 3 columns on large screens.

## End

Overall, this is a solid project for beginner and intermediate developers learning React with TypeScript, Context API, custom hooks, and React Bootstrap. Feel free to swap Bootstrap for Tailwind, Sass, or plain CSS.

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
