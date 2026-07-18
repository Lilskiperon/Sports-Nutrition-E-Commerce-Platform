# NG-MASSA Sports Nutrition E-Commerce Platform

NG-MASSA is a full-stack single-page e-commerce application for discovering and purchasing sports nutrition products. It includes a React storefront, a Node.js/Express REST API, MongoDB persistence, Redis-backed token storage, and Stripe Checkout integration.

## Features

- Guest sessions, registration, login, and JWT refresh tokens
- Live product search, filtering, sorting, and catalog navigation
- Packaging and flavor variants
- Persistent shopping cart and quantity management
- Wishlist and product comparison
- Discount coupons and Stripe Checkout
- User profiles and order history
- Administration pages for products, orders, and customers
- Unit, component, and end-to-end tests

## Technology stack

- Frontend: React 18, Vite, Zustand, React Router, MUI, Emotion, Axios, Framer Motion
- Backend: Node.js, Express, Mongoose, MongoDB, Redis, JWT, Stripe
- Testing: Jest, SuperTest, React Testing Library, Cypress

## Local setup

### Backend

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

Replace every placeholder in `.env` before starting the API.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The frontend expects the API at `http://localhost:5000` during local development.

## Tests

```bash
cd backend && npm run test:unit
cd frontend && npm run test:unit
cd frontend && npm run test:e2e
```

## Security

Local `.env` files, credentials, generated test reports, videos, and dependency folders are intentionally excluded. Use test credentials for local Stripe integration and never commit production secrets.
