# FreshCart

An e-commerce web app built with Next.js and TypeScript: product browsing
by category and brand, search and filters, product details with reviews,
cart and wishlist, checkout, and order history.

**Live site:** https://fresh-cart-gilt-gamma.vercel.app

## Features

- Sign up and login with email verification and password reset
- Browse products by category and brand, with search and filtering
- Product pages with images, details, and customer reviews
- Cart and wishlist that also work for guests
- Checkout with order summary, plus order tracking and history
- Profile management and protected pages for signed-in users
- Responsive layout for mobile and desktop

## Tech stack

- Next.js (App Router) and TypeScript
- Tailwind CSS
- Redux Toolkit for client state
- React Hook Form and Zod for forms and validation
- Axios for API requests

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Project structure

```
src/app/         Pages (App Router)
src/components/  Shared UI components
src/features/    Feature modules: auth, cart, products, wishlist, orders
src/store/       Redux store
src/lib/         Shared helpers and configuration
public/          Static assets
```
