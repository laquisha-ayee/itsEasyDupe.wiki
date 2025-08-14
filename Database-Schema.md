# Database Schema


##  Schema Diagram

![Database Schema](https://raw.githubusercontent.com/laquisha-ayee/ets_easy/main/docs/schema-diagram.png)

_Above: Visual representation of tables and relationships._

---

##  Tables Overview

### `users`
- `id`: Primary key
- `username`: Unique string
- `email`: Unique string
- `hashed_password`: Secure password storage

### `products`
- `id`: Primary key
- `title`: Product name
- `description`: Text description
- `price`: Decimal value
- `image_url`: Link to product image
- `seller_id`: Foreign key → `users.id`

### `orders`
- `id`: Primary key
- `user_id`: Foreign key → `users.id`
- `total`: Decimal value
- `status`: Enum (e.g., pending, shipped, delivered)

### `order_items`
- `id`: Primary key
- `order_id`: Foreign key → `orders.id`
- `product_id`: Foreign key → `products.id`
- `quantity`: Integer

---

##  Relationships

- A `user` can be a buyer or seller
- A `seller` can list many `products`
- A `buyer` can place many `orders`
- Each `order` contains multiple `order_items`
- Each `order_item` links to a specific `product`

---


