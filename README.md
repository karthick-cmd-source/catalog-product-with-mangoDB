# Product Catalog Backend (MongoDB)

This is a Node.js + Express backend for a Product Catalog application using MongoDB (Mongoose).
Generated and converted for the user by ChatGPT.

## Features
- CRUD endpoints for products
- Pagination, filtering, sorting, and basic search support
- Mongoose model for Product
- Environment configuration via .env

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file in the project root with:
```env
MONGO_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/product_catalog?retryWrites=true&w=majority
PORT=5000
```

3. Run locally:
```bash
npm run dev
```

## API Endpoints
- `POST /api/products` - Create product
- `GET /api/products` - List products (query params: page, limit, category, minPrice, maxPrice, sortBy, order, q)
- `GET /api/products/:id` - Get product by id
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product

