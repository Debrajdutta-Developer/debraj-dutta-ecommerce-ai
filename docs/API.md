# API Documentation

## Base URL
```
http://localhost:5000/api
```

## Authentication

All protected endpoints require a JWT token in the Authorization header:
```
Authorization: Bearer <token>
```

## Core Endpoints

### Products

#### Get All Products
```
GET /products
```

Query Parameters:
- `page` (number): Page number (default: 1)
- `limit` (number): Items per page (default: 10)
- `category` (string): Filter by category
- `search` (string): Search term

#### Get Product by ID
```
GET /products/:id
```

#### Create Product (Admin)
```
POST /products
Content-Type: application/json

{
  "name": "Product Name",
  "description": "Description",
  "price": 99.99,
  "category": "Electronics",
  "image": "image_url",
  "stock": 100
}
```

### Users

#### Register
```
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "name": "User Name"
}
```

#### Login
```
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

#### Get Profile
```
GET /users/profile
Authorization: Bearer <token>
```

### Orders

#### Get User Orders
```
GET /orders
Authorization: Bearer <token>
```

#### Create Order
```
POST /orders
Authorization: Bearer <token>
Content-Type: application/json

{
  "items": [
    {
      "productId": "product_id",
      "quantity": 2
    }
  ],
  "shippingAddress": "123 Main St",
  "paymentMethod": "card"
}
```

### AI Services

#### Get Recommendations
```
GET /ai/recommendations?userId=USER_ID&limit=5
Authorization: Bearer <token>
```

#### AI Chat
```
POST /ai/chat
Content-Type: application/json

{
  "message": "Can you recommend a laptop?",
  "userId": "user_id" (optional)
}
```

#### Smart Search
```
GET /ai/search?q=wireless%20headphones
```
