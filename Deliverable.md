## Logo 
## Definitive verbal model 

## Definitive verbal model
### Project description
Jewelry Store is a web application, developed by God's programmers with Laravel 13 and MySQL, for selling luxury watches (such as Rolex, Audemars Piguet and Richard Mille) and fine jewelry made of gold, diamonds and other precious stones. Users can explore a curated catalog, find pieces quickly, and place and pay for orders online. Administrators manage the catalog from an independent admin panel.

### Scope
The application has two independent sections that share one login system:

**End-user section (`/`)**
- Browse the product catalog grouped by category and view each product's details (material, weight, price, stock and image).
- Search products by name or material and filter them by category and price range.
- See the top 3 best-selling products.
- Register, log in and log out.
- Add products to a cart and check out, which creates an order with its items and a payment.
- Review their own orders (list, detail and cancellation) and download the order invoice as a PDF.

**Admin section (`/admin`)**
- Accessible only to users with the admin role.
- Full management (create, list, edit, delete or deactivate) of products and categories.

**Out of scope**
- Integration with real payment gateways: payments are registered and verified inside the application.
- Shipping logistics and package tracking.
- Physical store inventory synchronization and multi-vendor selling.

### Actors
- **Visitor:** a guest who browses the catalog, searches, filters and sees the best-selling products, but must register or log in to buy.
- **Registered user (client):** everything a visitor can do, plus managing a cart, placing and paying orders, reviewing or cancelling their orders, and downloading invoices.
- **Administrator:** a user with the admin role who manages products and categories from the admin panel.

### Benefits
- **For users:** a trustworthy and fast way to find and buy high-value pieces, with detailed product information, useful search and filters, and a clear record of every order and its invoice.
- **For the business:** a centralized catalog and stock control, visibility of the best-selling products to guide decisions, and sales records linked to their payments.
- **For the team:** a clean MVC architecture with defined programming rules, so the application is easy to maintain and extend in future deliverables.

Tres cosas que asumí y conviene confirmar:
- Nombre de la tienda: puse "Jewelry Store". Si el logo "JM" es de la marca de la tienda, dime qué significa y lo cambio.
- Pagos: los dejé fuera de pasarelas reales (se registran y verifican dentro de la app), porque el diagrama no tiene nada de pasarela y el backlog solo incluye "process, verify".
- Actor registrado: lo llamé "Registered user (client)" y no "customer", porque la regla del curso dice usar siempre "user".  

## Class diagram
## Architecture diagram