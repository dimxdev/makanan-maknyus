**English** | [Bahasa Indonesia](README.id.md)

# Makanan Maknyus

Makanan Maknyus is a web-based food ordering system for a restaurant or food stall that serves Indonesian dishes. Customers register, log in, browse a menu of dishes, fill a cart, check out by choosing a payment method and a delivery service, and see or cancel their orders. A separate admin area lets the staff manage the menu, the orders and their delivery status, and the registered users.

It was built as a university course project, and it is a classic server-rendered PHP application on top of a MySQL database: each page is a PHP file that reads from or writes to the database, with Bootstrap-based styling and some JavaScript for the shopping cart.

## Screenshots

<p align="center">
  <img src="docs/screenshots/makanan-maknyus-1.webp" width="100%" alt="Makanan Maknyus" />
</p>
<p align="center">
  <img src="docs/screenshots/makanan-maknyus-2.webp" width="49%" alt="Makanan Maknyus" />
  <img src="docs/screenshots/makanan-maknyus-3.webp" width="49%" alt="Makanan Maknyus" />
</p>

## Features

### Customer side

- Registration with checks for empty fields, matching passwords, a minimum password length of 6, a minimum phone number length of 10, a valid email, and unique email, phone number, and username.
- Login and logout with PHP sessions. A visitor who is not logged in is sent to the login page when opening a page that needs an account.
- Home page with recommended dishes, and a menu page listing all dishes with name, description, price, and photo.
- A shopping cart in a side tab on the menu page. The cart is kept in the browser (`localStorage`) until checkout.
- Checkout (`pemesanan.php`) with a summary of the order, a payment method (QRIS or cash on delivery), and a delivery service chosen from the database (Gojek, Grab, Uber, Shopee Antar, TokoDelivery in the sample data). Placing the order stores the order, its items, and a delivery record.
- "My Orders" page listing the user's orders, with an option to delete an order.

### Admin side (`admin/`)

- Separate admin login.
- Dashboard with counts of dishes, users, and orders, total revenue from delivered orders, and the number of deliveries that are on the way, delivered, or cancelled.
- Menu management: list, add (with image upload), update, and delete dishes.
- Order management: list orders, view the order details, update the delivery status (on the way, delivered, cancelled), and delete orders.
- User management: list, update, and delete registered users.

## Tech stack

- PHP with `mysqli` (server-rendered pages and sessions)
- MySQL (schema and sample data in `Database/tubesbasdatfix.sql`)
- HTML, CSS (Bootstrap, Font Awesome, animation libraries), and JavaScript (cart logic)
- The admin area uses a dashboard template with jQuery and chart libraries

## Database

The SQL file creates these tables: `users`, `admin`, `makanan` (dishes), `orders`, `order_item`, `delivery`, and `jasaantar` (delivery services). It also inserts 16 sample dishes, the delivery services, a sample user, and an admin account. Passwords are stored as MD5 hashes, which is acceptable for a course demo but should be replaced with `password_hash()` before any real use.

## Project structure

```
index.php                 home page
menu.php                  menu and cart
pemesanan.php             checkout
orderan.php               the user's orders
hapusorder.php            delete an order
login.php, registration.php, logout.php
Koneksi/koneksi.php       database connection settings
Database/                 SQL dump (schema and sample data)
admin/                    admin pages (dashboard, menu, orders, users)
css/, js/, images/        styles, scripts, dish photos and icons
docs/screenshots/         screenshots used in this README
```

## Getting started

### Prerequisites

A PHP and MySQL environment such as XAMPP, Laragon, or a PHP installation with a MySQL server.

### Setup

1. Clone the repository into your web server folder (for XAMPP, `htdocs`).
2. Create a MySQL database and import `Database/tubesbasdatfix.sql` into it (phpMyAdmin or the `mysql` command line).
3. Open `Koneksi/koneksi.php` and set the server name, user, password, and database name to match your database. The file ships with the database name `tugascc` and a user for it, so either create those or edit the values.
4. Start Apache and MySQL, then open `http://localhost/<folder-name>/` in a browser. The admin area is at `http://localhost/<folder-name>/admin/`.

## Context

University course project (a database-backed web application). The SQL dump was generated in January 2025.
