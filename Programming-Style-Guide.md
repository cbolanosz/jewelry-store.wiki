## Manual Coding Style Guide

### Files
- Files use UTF-8 encoding and LF line endings.
- PHP files start with `<?php`, followed by a blank line, the author comment and the namespace:
  ```php
  <?php

  /* Author: Name Lastname */

  namespace App\Http\Controllers;
  ```
- Keep lines under 120 characters.

### Indentation
- Indent with 4 spaces. Never use tabs.

### Braces
- The opening brace of classes and methods goes on its own line.
- The opening brace of control structures (`if`, `foreach`, `while`) goes on the same line.
- Always use braces, even for single-line blocks.
  ```php
  class ProductController extends Controller
  {
      public function index(): View
      {
          if ($isAvailable) {
              $viewData['status'] = 'available';
          }
      }
  }
  ```

### Spacing
- One space after control keywords: `if (`, `foreach (`.
- One space around operators: `$stock > 0`, `$total = $price * $quantity`.
- One space after each comma: `['a', 'b']`, `with('viewData', $viewData)`.
- No space before the return type colon: `public function show(string $id): View`.
- No spaces around the concatenation operator: `'Product '.$product->getName()`.

### Strings
- Use single quotes. Build dynamic strings with concatenation instead of variable interpolation.

### Arrays
- Use the short syntax `[]`, never `array()`.
- Multiline arrays have one element per line and a trailing comma:
  ```php
  $viewData = [
      'title' => __('product.title'),
      'products' => $products,
  ];
  ```

### Imports
- One `use` statement per line, right after the namespace.
- Sorted alphabetically. Remove unused imports.

### Blank lines
- One blank line between methods.
- One blank line before `return` when the method has more statements.
- Never two consecutive blank lines, and no blank line right after the opening brace of a class or method.

### Objects
- Create objects without parentheses when the constructor receives no arguments: `new Product`.

### Comments
- Write comments in English and only when they explain why something is done.
- Never leave commented-out code.
- Models document their columns in the PHPDoc block defined in [[Programming Rules]].

### Naming format
| Element | Format | Example |
|---|---|---|
| Classes and their files | PascalCase | `AdminProductController.php` |
| Methods and variables | camelCase | `getCreatedAt()`, `$viewData` |
| Database tables and columns | snake_case | `order_items`, `unit_price` |
| Language keys | snake_case | `__('product.add_to_cart')` |
| Route names | entity.action | `admin.product.index` |
| View folders | lowercase, singular | `resources/views/product/` |
| View files | same name as the controller method | `show.blade.php` |

### Blade views
Pint does not format Blade files, so follow these rules manually:
- Indent with 4 spaces.
- One Blade directive per line (`@if`, `@foreach`, `@csrf`, ...).
- Leave one space between a directive and its parentheses: `@if ($product->getStock() > 0)`.
- Close every directive at the same indentation level where it was opened.
- Leave one space inside echo braces: `{{ $product->getName() }}`.
- Use double quotes for HTML attributes.
- Use Bootstrap classes instead of inline `style` attributes.
  ```blade
  {{-- Author: Name Lastname --}}
  @extends('layouts.app')

  @section('content')
      @foreach ($viewData['products'] as $product)
          <div class="card">
              <h5 class="card-title">{{ $product->getName() }}</h5>
              @if ($product->getStock() > 0)
                  <span class="badge bg-success">{{ __('product.available') }}</span>
              @endif
          </div>
      @endforeach
  @endsection
  ```

---

## Using Laravel Pint

### What is Laravel Pint?
[Laravel Pint](https://laravel.com/docs/pint) is the official Laravel code style fixer. It reads every PHP file of the project and rewrites its formatting (spaces, braces, quotes, imports, blank lines) so all the code looks as if one person wrote it. It never changes what the code does.

### Why we use it
- Every team member writes code with the same style without memorizing formatting rules.
- Reviews focus on logic and rules, not on spaces and quotes.
- Commits do not mix real changes with formatting noise.

### Installation
Pint is already included in the project as a development dependency (`laravel/pint` in `composer.json`). Running `composer install` installs it in `vendor/bin/pint`.

### Configuration
The project does not use a `pint.json` file. Pint applies its default **Laravel preset**, which is the official style of the framework.

### Commands
Run every command from the root of the project.

| Command | What it does |
|---|---|
| `./vendor/bin/pint` | Fixes the style of every PHP file in the project |
| `./vendor/bin/pint app/Models/Product.php` | Fixes a single file (a folder also works) |
| `./vendor/bin/pint --dirty` | Fixes only the files with uncommitted changes |
| `./vendor/bin/pint --diff=main` | Fixes only the files changed since your branch left `main` |
| `./vendor/bin/pint --test` | Only reports style errors; it does not change any file |
| `./vendor/bin/pint -v` | Fixes the files and shows the changes it made |

On Windows, use `vendor\bin\pint` instead of `./vendor/bin/pint`.

### Workflow
1. **Before every commit:** run `./vendor/bin/pint` (or `./vendor/bin/pint --dirty`) and include the formatted files in the commit.
2. **Before opening a pull request:** run `./vendor/bin/pint --test`. It must not report any file.
3. **During the review:** the architect runs `./vendor/bin/pint --test`. Pull requests with style errors are rejected and referred to this page.

### Reading the output
- When Pint fixes files, it lists each file and the rules it applied (for example `single_quote` or `ordered_imports`).
- With `--test`, Pint lists the files that need fixing and changes nothing. If it lists no files, the code already follows the style.

### Example
Code before running Pint:
```php
<?php
namespace App\Http\Controllers;
use Illuminate\View\View;
use App\Models\Product;
use Illuminate\Http\Request;

class ProductController extends Controller {


    public function show(string $id) : View {
        $viewData = array();
        $product = new Product();
        $viewData["title"] = "Product " . $product->getName();
        if($product->getStock()>0) $viewData['available'] = true;


        return view('product.show')->with('viewData',$viewData);
    }
}
```

The same code after running `./vendor/bin/pint`:
```php
<?php

namespace App\Http\Controllers;

use App\Models\Product;
use Illuminate\View\View;

class ProductController extends Controller
{
    public function show(string $id): View
    {
        $viewData = [];
        $product = new Product;
        $viewData['title'] = 'Product '.$product->getName();
        if ($product->getStock() > 0) {
            $viewData['available'] = true;
        }

        return view('product.show')->with('viewData', $viewData);
    }
}
```

### What Pint does not do
Pint only formats PHP code. It does not check:
- Blade views (see the Manual Coding Style Guide).
- Naming, English usage or `$viewData` usage.
- Architecture rules such as getters, setters or Form Requests.

Those rules are checked in the review, following the Manual Coding Style Guide and [[Programming Rules]].

### Troubleshooting
| Problem | Solution |
|---|---|
| `vendor/bin/pint: No such file or directory` | Run `composer install` first |
| `Permission denied` | Run `php vendor/bin/pint` instead |
| Pint changed files you did not touch | Use `./vendor/bin/pint --dirty` to format only your changes |

---