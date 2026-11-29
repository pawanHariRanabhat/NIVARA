# NIVARA – E-Commerce Platform for Made in Nepal Products

NIVARA is a web-based e-commerce platform developed to promote and sell authentic Nepali products. It provides an online marketplace where local artisans, craftsmen, and businesses can showcase traditional Nepali products to customers.

The project was developed as part of the Bachelor of Computer Application (BCA) program.

## Project Objectives

- Promote authentic Made in Nepal products.
- Provide an online marketplace for Nepali artisans and businesses.
- Make it easier for customers to browse and purchase Nepali products.
- Provide administrators with tools to manage products, categories, users, and orders.

## Technologies Used

**Frontend**
- HTML
- Tailwind CSS
- JavaScript

**Backend**
- PHP

**Database**
- MySQL

**Development Environment**
- XAMPP
- Visual Studio Code
- phpMyAdmin

**Payment**
- eSewa demo/test integration
- Cash on Delivery (COD)

## Main Features

### Customer Module
- User registration and login
- Profile management
- Browse and search products
- View product details
- Shopping cart management
- Checkout and order placement
- Cash on Delivery
- Demo eSewa payment integration
- Order history
- Reviews and enquiries

### Admin Module
- Admin authentication
- Dashboard
- Product management
- Category management
- Inventory and stock management
- Order management
- User management
- Review management
- Basic reports

## Project Structure

The repository contains the PHP application files, assets, database files, and reusable components.

- `adminpanel143/` – Admin panel
- `assets/` – Website assets
- `database/` – Database backup
- `includes/` – Shared PHP components

## Installation and Setup

Follow these steps to run NIVARA locally.

1. Install [XAMPP](https://www.apachefriends.org/).
2. Clone or download this repository.
3. Copy the NIVARA project folder into the XAMPP `htdocs` directory.
4. Start Apache and MySQL from the XAMPP Control Panel.
5. Open phpMyAdmin in your browser.
6. Create a MySQL database and import the SQL file provided in the `database/` folder.
7. Configure the database connection in the project configuration file.
8. Open the following address in your browser:

   `http://localhost/NIVARA/`

## Payment Integration

NIVARA includes a demo/test implementation of eSewa payment integration for exploring the payment workflow.

It should not be considered a verified live payment integration. Cash on Delivery is also available.

## Project Limitations

- The eSewa integration is for demo/testing purposes.
- The platform is an academic project and requires further security and performance improvements before production deployment.
- Advanced features such as real-time order tracking and product recommendation systems are not currently included.

## Future Improvements

- Production-ready payment gateway integration
- Mobile application development
- Nepali language support
- Real-time customer support
- Improved search and product filtering
- Enhanced security and scalability
- Cloud deployment

## Project Status

Completed academic project. Further improvements and deployment enhancements are possible.

## Author

Pawan Hari Ranabhat

Bachelor of Computer Application (BCA)
