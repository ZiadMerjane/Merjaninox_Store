# Merjaninox Store

Small PHP/MySQL storefront (stainless-steel/inox home products: kitchen, doors, windows,
security, bathroom).

## Setup

1. Copy `.env.example` to `.env` and fill in your real database credentials:
   ```
   cp .env.example .env
   ```
2. Create the `merjaninox_store` MySQL database and a `products` table (schema not currently
   included in this repo).
3. Serve `index.php` with a PHP-enabled web server (e.g. PHP's built-in server: `php -S
   localhost:8000`).

## Known limitations

- `cart.php` is referenced from navigation/`products.php` but does not exist — only a static
  `cart.html` stub is present, so the cart flow is currently non-functional.
- No `products` table schema is included; the database must be created manually.
