# Food Management System

A simple beginner-friendly food ordering app built with Next.js App Router. It uses API routes for server-side JSON file operations and stores data in plain files under `/data`.

## Features

- Customer menu with categories, food cards, cart quantity controls, and checkout
- Checkout form that places orders
- Admin menu management for adding, editing, and deleting food items
- Admin order management with status updates
- JSON storage using `fs/promises`

## Run the Project

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

## Pages

- `/` - Customer food menu and cart
- `/checkout` - Simple checkout form
- `/admin/menu` - Admin food management
- `/admin/orders` - Order management

## API Routes

- `GET /api/menu`
- `POST /api/menu`
- `PUT /api/menu/[id]`
- `DELETE /api/menu/[id]`
- `GET /api/orders`
- `POST /api/orders`
- `PUT /api/orders/[id]`

## Data Files

- `/data/menu.json`
- `/data/orders.json`
