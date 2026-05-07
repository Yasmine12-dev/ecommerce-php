# ecommerce-php
A PHP  based e-commerce web application with user authentication, product management, shopping cart, and order system.
 🛒 E-Commerce Web Application
📌 Project Overview
This is a **PHP-based dynamic e-commerce web application** designed to simulate a real-world online shopping platform. The system is built using **server-side PHP programming**, with **MySQL used for data persistence**, while **HTML and CSS are used only for structure and presentation purposes**.
The main focus of this project is the implementation of **backend logic using PHP**, including authentication, product management, cart system, and order processing.
 🎯 Project Purpose
The goal of this project is to demonstrate strong understanding of:
* Server-side web development using PHP
* Database integration and management
* Session handling and user authentication
* CRUD operations (Create, Read, Update, Delete)
* Real-world e-commerce system architecture

This project is intended for academic evaluation in a PHP development module.
 ⚙️ Technologies Used
  Backend (Core System)

* PHP (main programming language)
* MySQL (database system)
  Frontend (Presentation Layer Only)

* HTML5 (structure)
* CSS3 (styling)

> ⚠️ Note: HTML and CSS are only used to display data processed by PHP.
> The core logic and functionality are fully handled by PHP.
 🧠 Key Features
 👤 User System

* User registration and login
* Secure password hashing
* Session-based authentication
* Profile management
 🛍️ Product System

* Display product catalog
* Product details page
* Category filtering
* Admin product management (add/edit/delete)
* Stock management
  🛒 Shopping Cart

* Add/remove products
* Update quantities
* Dynamic total calculation (server-side)
* Session-based cart handling
  📦 Order System

* Checkout process handled in PHP
* Order storage in database
* Order history for users
* Admin order status management (pending, processing, completed)
 🧑‍💻 Admin Panel

* Secure admin authentication
* Product & category management
* Order management
* Basic dashboard overview
 🗄️ Database Structure

The system is built around a relational MySQL database including:

* users
* products
* categories
* cart
* orders
* order_items

Each table is designed to support full relational e-commerce functionality with proper foreign key relationships.
 🏗️ System Architecture

The application follows a **server-side architecture centered on PHP**, structured as:

* Presentation Layer → HTML/CSS (UI only)
* Application Layer → PHP (business logic)
* Data Layer → MySQL (data storage)

All user actions are processed through PHP scripts on the server.
 📁 Project Structure

```text
ecommerce-php/

├── assets/
│   ├── css/
│   ├── images/

├── config/
│   └── database.php

├── includes/

├── admin/

├── user/

├── uploads/

├── index.php
├── login.php
├── register.php
├── products.php
├── cart.php
├── checkout.php
├── logout.php
└── README.md
  🔐 Security Features

* Password hashing using PHP secure functions
* SQL injection prevention using prepared statements
* Session-based authentication system
* Input validation and sanitization
 🚀 Development Approach

The project is developed using a modular PHP structure:

1. Requirement analysis
2. Database design
3. Backend development in PHP
4. Frontend integration (HTML/CSS)
5. Testing and debugging
6. Final deployment

Version control is managed using Git & GitHub.
 📌 Important Note

This project is fundamentally a **PHP-driven web application**, where:

* PHP handles all logic, processing, and backend operations
* MySQL handles all persistent data storage
* HTML/CSS only serve as the interface layer for user interaction

The focus is on demonstrating **backend development mastery in PHP**, not frontend complexity.
 📈 Future Improvements

* Payment gateway integration
* Email notifications system
* Product reviews and ratings
* Wishlist feature
* API development for mobile applications
 👥 Team

This project is developed collaboratively as part of an academic computer science engineering assignment.

