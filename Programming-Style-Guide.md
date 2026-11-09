## Using Laravel Pint

### What is Laravel Pint?
[Laravel Pint](https://laravel.com/docs/pint) is the official Laravel code style fixer. It reads every PHP file of the project and rewrites its formatting (spaces, braces, quotes, imports, blank lines) so all the code looks as if one person wrote it. It never changes what the code does.

### Why we use it
- Every team member writes code with the same style without memorizing formatting rules.
- Reviews focus on logic and rules, not on spaces and quotes.
- Commits do not mix real changes with formatting noise.

### Configuration
The project does not use a `pint.json` file. Pint applies its default **Laravel preset**, which is the official style of the framework.

### Commands
Run every command from the root of the project.

| Command | What it does |
|---|---|
| `./vendor/bin/pint` | Fixes the style of every PHP file in the proje
| `./vendor/bin/pint app/Models/Product.php` | Fixes a single file (a folder also works) |
| `./vendor/bin/pint --dirty` | Fixes only the files with uncommitted
| `./vendor/bin/pint --diff=main` | Fixes only the files changed since your branch left `main` |
| `./vendor/bin/pint --test` | Only reports style errors; it does not
| `./vendor/bin/pint -v` | Fixes the files and shows the changes it made |

On Windows, use `vendor\bin\pint` instead of `./vendor/bin/pint`.

### Workflow
1. **Before every commit:** run `./vendor/bin/pint` (or `./vendor/bin/e formatted files in the commit.
2. **Before opening a pull request:** run `./vendor/bin/pint --test`. It must not report any file.
3. **During the review:** the architect runs `./vendor/bin/pint --testrrors are rejected and referred to this page.

### Reading the output
- When Pint fixes files, it lists each file and the rules it applied (for example `single_quote` or `ordered_imports`).
- With `--test`, Pint lists the files that need fixing and changes nothe code already follows the style.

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
- Blade views.
- Naming, English usage or `$viewData` usage.
- Architecture rules such as getters, setters or Form Requests.

Those rules are checked in the review, following [[Programming Rules]].

### Troubleshooting
| Problem | Solution |
|---|---|
| `Permission denied` | Run `php vendor/bin/pint` instead |
| Pint changed files you did not touch | Use `./vendor/bin/pint --dirty` to format only your changes |