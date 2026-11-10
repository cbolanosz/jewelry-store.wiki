Every pull request must follow these rules. The architect reviews each pull request and will reject or revert any change that breaks them, referring the author to this page and to the [[Programming Style Guide]].

## Route Rules
- Every route must point to a controller method. Routes never contain business logic, validations or HTML. The only closures allowed are those of `Route::middleware()->group()`, which contain only routes.
- Use the string-based controller reference in every route:
  ```php
  Route::get('/products/{id}', 'App\Http\Controllers\ProductController@show')->name('product.show');
  ```
- `Auth::routes();` is the only route that does not use the string-based format.
- Routes that share a middleware are declared inside one group:
  ```php
  Route::middleware('admin')->group(function () {
      Route::get('/admin/products', 'App\Http\Controllers\Admin\AdminProductController@index')->name('admin.product.index');
  });
  ```
- Admin routes use the `Admin` namespace and the `admin.` name prefix.
- Route names follow `entity.action` in singular; URLs use plural nouns.
- Separate `routes/web.php` into sections with a comment and a blank line between them.

## Controller Rules
- Never delete `Controller.php`; every controller extends it.
- Type every parameter and declare the return type after the signature: `public function show(string $id): View`.
- Do not use route model binding: receive the id as `string $id` and query the model.
- Send data to views only through an associative array named `$viewData`, even for a single value. Never use `compact()`.
  ```php
  $viewData = [];
  $viewData['title'] = __('product.title');
  $viewData['product'] = Product::findOrFail($id);

  return view('product.show')->with('viewData', $viewData);
  ```
- Never use `echo`, `dd`, `die` or `var_dump`, and never write HTML in a controller.
- Controllers query Eloquent models directly. Do not use constructors.
- The only injected dependencies are Form Requests and the interfaces of `app/Contracts`, received as typed method parameters (e.g. `download(SalesReportGenerator $reportGenerator, string $format)`).
- A controller method never calls another controller method. Helpers live in `app/Util` as static methods (e.g. `CartUtil::buildOrder()`).
- Each method has the same name as the view it returns, and views live in a folder named after the controller: `ProductController@show` → `resources/views/product/show.blade.php`.
- Use readable variable names and single quotes.

## Validation Rules
- Never validate inside a controller, and never call `$request->validate()`.
- Every form is validated with a Form Request in `app/Http/Requests` (e.g. `StoreProductRequest`, `UpdateProductRequest`), received as a typed parameter.

## Model Rules
- Every model starts with a PHPDoc block listing each column, its type and its relationships:
  ```php
  /**
   * PRODUCT ATTRIBUTES
   * $this->attributes['id'] - int - contains the product primary key (id)
   * $this->attributes['name'] - string - contains the product name
   * $this->attributes['category_id'] - int - contains the associated category id
   * $this->attributes['created_at'] - timestamp - contains the product creation date
   * $this->attributes['updated_at'] - timestamp - contains the product update date
   * $this->category - Category - contains the associated category
   */
  ```
- Every column is accessed only through typed getters and setters using `$this->attributes['column']`. Never access `$model->column` or `$model['column']` outside the model.
- Provide `getId()` but never `setId()`.
- Provide `getCreatedAt()` and `getUpdatedAt()`, without setters.
- Configure `$fillable`. Use `HasFactory` only if the model has a factory in `database/factories`.
- Each association of the class diagram becomes a relationship method in both models, each with its own getter and setter (e.g. `category()`, `getCategory()`, `setCategory()`).
- Use eager loading (`with()`) to avoid N+1 queries.
- Methods follow this order:
  1. Primitive setters
  2. Primitive getters (including `getCreatedAt()` and `getUpdatedAt()`)
  3. Relationship methods and their getters and setters
  4. Domain methods from the class diagram (e.g. `calculateTotal()`)
- Each block starts with its section comment: `// Setters`, `// Getters`, `// Relationships` and `// Domain methods`.

## Database Rules
- Every database change is made through a migration, in chronological order, and each migration changes only one table.
- Table names are plural and column names are `snake_case`.
- Every table includes `timestamps()`. Foreign keys use `foreignId('category_id')->constrained()`.
- Migrations only define the `up()` method.
- Use only Eloquent to access the database. Never write raw SQL or concatenate variables into queries.
- Test data is created with factories and seeders, and loaded with `php artisan db:seed`.

## View Rules
- Every view uses the `.blade.php` extension.
- End-user views extend `layouts.app`; admin views extend `layouts.admin`. Admin and end-user views are never shared.
- Never open or close PHP tags (`<?php ?>`) in a view; use only Blade directives.
- Every form includes `@csrf`.
- Read model data only through getters: `{{ $product->getName() }}`.
- Every visible text comes from a language file: `{{ __('product.title') }}`. Texts live in `resources/lang/en` and `resources/lang/es`, and both folders have the same files and keys.
- No business logic in views. Do not use `@vite` or NPM; load CSS and JS from a CDN or `public/`.
- Reuse layouts and partials instead of repeating markup.
- Indent Blade files with 4 spaces, and close every directive at the same indentation level where it was opened.
- Write one Blade directive per line, with one space before its parentheses: `@if ($product->getStock() > 0)`.
- Leave one space inside echo braces: `{{ $product->getName() }}`.
- Use double quotes for HTML attributes and Bootstrap classes instead of inline `style` attributes.

## Naming Rules
- Everything is written in English: code, routes, `$viewData` keys, language keys, comments, commits and documentation.
- Variables and attributes use `camelCase`, classes use `PascalCase` and database columns use `snake_case`.
- Always call the application user `user`, never `customer` or other synonyms.

| Element | Format | Example |
|---|---|---|
| Classes and their files | PascalCase | `AdminProductController.php` |
| Methods and variables | camelCase | `getCreatedAt()`, `$viewData` |
| Database tables and columns | snake_case | `order_items`, `unit_price` |
| Language keys | snake_case | `__('product.add_to_cart')` |
| Route names | entity.action | `admin.product.index` |
| View folders | lowercase, singular | `resources/views/product/` |
| View files | same name as the controller method | `show.blade.php` |

## Architecture Rules
- The project follows Laravel's MVC and Active Record pattern: routes → controllers → Eloquent models → Blade views.
- Do not create service, repository, action or DTO layers, or constructor dependency injection.
- `app/Util` holds the helpers: static methods only, without constructors (e.g. `CartUtil`, `AlliedProductUtil`, `ExchangeRateUtil`).
- Interfaces are allowed for dependency inversion. The interface lives in `app/Contracts` (e.g. `SalesReportGenerator`), its implementations live in their own folder (e.g. `app/Reports/PdfSalesReportGenerator` and `app/Reports/ExcelSalesReportGenerator`), and the implementation is chosen in `AppServiceProvider`.
- The JSON web service lives in `routes/api.php`, with controllers in `App\Http\Controllers\Api` and the JSON format defined by an API Resource in `app/Http/Resources` (e.g. `ProductResource`).
- External service URLs and keys are read from `.env` through `config/services.php`. Keys are never committed.
- Keep one convention for each concern so every team member knows where each piece of code lives.
- Ask the architect before installing a Composer package or creating a folder that is not part of the standard Laravel structure.

## General Rules
- Add the author at the top of every file you create:
  - PHP, right after `<?php`: `/* Author: Name Lastname */`
  - Blade, first line: `{{-- Author: Name Lastname --}}`
- Apply DRY and ETC (Easy To Change).
- Write comments in English and never leave commented-out code.
- Run Laravel Pint before every commit (see [[Programming Style Guide]]).

## Git and Pull Request Rules
- Never push directly to `main`.
- Each team member works on a personal branch named after their GitHub username in lowercase: `cbolanosz`, `peejhay55`. Never commit on another member's branch.
- Commit with your own GitHub account, or with the email verified on it, so every commit shows its real author.
- Make small commits, one per logical change, with English messages in the imperative mood (e.g. `Add Product migration and model`).
- Before opening a pull request, update your branch with `git pull origin main` and run `./vendor/bin/pint --test`.
- Open a pull request from your branch to `main`. It is merged only after the architect's review; if it breaks the rules, it is rejected and the author is referred to this page and to the [[Programming Style Guide]].
- If a change that breaks the rules reaches `main`, the architect reverts it with `git revert`. The history of `main` is never rewritten.
- After your pull request is merged, keep working on your branch and update it with `git pull origin main`.
- Reference the issue in every pull request: `Refs #N` for partial work and `Closes #N` for the final one.
- Move your issue in GitHub Projects when you start and when you finish.