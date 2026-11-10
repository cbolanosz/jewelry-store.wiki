## Logo 

<img width="654" height="654" alt="Pasted image" src="https://github.com/user-attachments/assets/b55ef58e-e73a-47ea-b9d4-94f96a4141c7" />

## Definitive verbal model

### Project description
Jewelry Men is a web application, developed by God's programmers with Laravel 13 and MySQL, for selling luxury watches (such as Rolex, Audemars Piguet and Richard Mille) and fine jewelry made of gold, diamonds and other precious stones. Users can explore a curated catalog, find pieces quickly, and place orders online with a simulated payment. Administrators manage the catalog from an independent admin panel.

### Scope
The application has two independent sections that share one login system:

**End-user section (`/`)**
- Browse the product catalog grouped by category and view each product's details (material, weight, price, stock and image).
- Search products by name or material and filter them by category and price range.
- See the top 3 best-selling products.
- Register, log in and log out.
- Add products to a cart and check out, which creates an order with its items and a simulated payment.
- Review their own orders (list, detail and cancellation) and download the order invoice as a PDF.

- Switch the interface between English and Spanish.
- See each product price converted to Colombian pesos with a third-party exchange rate API.
- Browse the products of an allied store, consumed from its JSON web service.

**Admin section (`/admin`)**
- Accessible only to users with the admin role.
- Full management (create, list, edit, delete or deactivate) of products and categories.
- Download a sales report in PDF or Excel.

**JSON web service (`/api/products`)**
- Lists the products in stock so other applications can consume them.

**Out of scope**
- Real payments and payment gateways: payments are only simulated and recorded inside the application.
- Shipping logistics and package tracking.
- Physical store inventory synchronization and multi-vendor selling.

### Actors
- **Visitor:** a guest who browses the catalog, searches, filters and sees the best-selling products, but must register or log in to buy.
- **Registered user (client):** everything a visitor can do, plus managing a cart, placing orders with a simulated payment, reviewing or cancelling their orders, and downloading invoices.
- **Administrator:** a user with the admin role who manages products and categories from the admin panel.

### Benefits
- **For users:** a trustworthy and fast way to find and buy high-value pieces, with detailed product information, useful search and filters, and a clear record of every order and its invoice.
- **For the business:** a centralized catalog and stock control, visibility of the best-selling products to guide decisions, and sales records linked to their payments.
- **For the team:** a clean MVC architecture with defined programming rules, so the application is easy to maintain and extend in future deliverables.

## Class diagram

<img width="1000" height="1282" alt="class-diagram" src="https://github.com/user-attachments/assets/f8743d6b-60dd-4ae2-aeb5-fdd6b939706f" />

## Architecture diagram

<img width="1630" height="820" alt="architecture-diagram" src="https://github.com/user-attachments/assets/8c4bd0bd-e639-41a0-95ed-7d55d2d06a88" />


