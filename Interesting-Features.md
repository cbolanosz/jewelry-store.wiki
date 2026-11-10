These are the four features of **Jewelry Men** that go beyond the traditional create, edit, delete and read operations. Line numbers point to the first line of each implementation on the `main` branch.

## 1. Product search and filters

End users search the catalog by product name or material and narrow the results by category and price range. Only active products that belong to an active category are returned, and the category of every product is eager loaded to avoid N+1 queries.

| Element | File | Line |
|---|---|---|
| Search and filter query | `app/Models/Product.php` | 208 |
| Controller that receives the filters | `app/Http/Controllers/ProductController.php` | 15 |
| Validation of the filters | `app/Http/Requests/ProductSearchRequest.php` | 16 |
| Search form and results | `resources/views/product/index.blade.php` | 15 |
| Route | `routes/web.php` | 9 |

**How to try it:** open `/products`, type `gold` in the search box, pick a category and set a price range.

## 2. Top 3 best-selling products

The home page shows the three products with the most units sold, together with the number of units. Cancelled orders and inactive products are excluded, and the units are added up with a single aggregated query.

| Element | File | Line |
|---|---|---|
| Best sellers query | `app/Models/Product.php` | 238 |
| Getter for the sold units | `app/Models/Product.php` | 155 |
| Controller of the home page | `app/Http/Controllers/HomeController.php` | 12 |
| Best sellers section | `resources/views/home/index.blade.php` | 29 |

**How to try it:** open `/`; the "Best sellers" section appears right below the header.

## 3. Shopping cart and checkout with a simulated payment

The cart lives in the session, so a visitor can fill it before logging in. During the checkout the application checks the stock of every product, creates the order with its items, discounts the stock, registers a simulated payment and confirms the order. Cancelling an order gives the stock back and refunds its approved payments.

| Element | File | Line |
|---|---|---|
| Add to cart with stock check | `app/Http/Controllers/CartController.php` | 28 |
| Checkout page | `app/Http/Controllers/CartController.php` | 72 |
| Order creation, stock update and payment | `app/Http/Controllers/CartController.php` | 88 |
| Cart totals built with the domain methods | `app/Util/CartUtil.php` | 14 |
| Simulated payment | `app/Models/Payment.php` | 137 |
| Payment verification | `app/Models/Payment.php` | 149 |
| Route | `routes/web.php` | 15 |

**How to try it:** log in as a client, add a product to the cart, open the cart and press "Proceed to checkout".

## 4. Order invoice in PDF

Every paid order can be downloaded as a PDF invoice with the customer data, the products, the totals and the payment details. The PDF is built with `barryvdh/laravel-dompdf` from a Blade view, and only the owner of the order can download it.

| Element | File | Line |
|---|---|---|
| Invoice generation | `app/Models/Order.php` | 206 |
| Check that the order is paid | `app/Models/Order.php` | 199 |
| Download action | `app/Http/Controllers/OrderController.php` | 46 |
| Invoice template | `resources/views/order/invoice.blade.php` | 6 |
| Route | `routes/web.php` | 30 |

**How to try it:** log in as a client, open a paid order in "My orders" and press "Download invoice (PDF)".