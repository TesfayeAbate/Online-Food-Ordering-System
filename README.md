# Online Food Ordering System

A complete multi-page food ordering website built with HTML5, CSS3, and Vanilla JavaScript ES6+. Data is persisted in `localStorage`; no server or build tools are required.

## Run

Open `index.html` directly in a modern browser. For best results, serve the folder with any static server, for example:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Demo Admin

- Email: `admin@food.com`
- Password: `admin123`

## Folder Guide

- `html/` - customer pages
- `html/admin/` - role-protected administration pages
- `css/` - global and page-specific styles
- `javascript/` - shared and page-specific behavior
- `assets/` - images and fonts

## Features

Authentication, customer registration, menu search/filter/sorting, food details, cart, checkout, payment mock flow, order history, live order tracking, profile editing, and a full admin area.

## localStorage Data

- `users`: `{ id, name, email, password, phone, address, role }`
- `session`: `{ userId, role }`
- `foods`: `{ id, name, category, price, description, image, rating, available }`
- `cart`: `{ foodId, name, price, qty, image }`
- `orders`: `{ id, userId, items, subtotal, deliveryFee, tax, total, address, status, paymentMethod, paymentStatus, createdAt, eta }`
- `payments`: `{ id, orderId, method, amount, status, createdAt }`

The app seeds demo users and foods on first load. Registering a customer or changing admin data updates `localStorage` immediately.
