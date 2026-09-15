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

Explicación en español

Introducción de la página

- La página tiene dos guías que se complementan: la manual describe cómo debe verse el código y Pint aplica automáticamente la parte de PHP.
- Dicen lo mismo sobre PHP, así que no se contradicen. Todo lo que aparece en la guía manual sobre PHP es exactamente lo que Pint deja al formatear.

Manual Coding Style Guide

Files (archivos)
- UTF-8 y LF: codificación de caracteres y tipo de salto de línea estándar en Linux y GitHub. Evita tildes rotas y diferencias falsas en Git entre Windows y Linux.
- Encabezado PHP: <?php, línea en blanco, comentario de autor (regla del enunciado) y namespace. Pint exige la línea en blanco después de <?php.
- 120 caracteres: es un límite recomendado para leer sin desplazarse horizontalmente. Pint no lo revisa.

Indentation (sangría)
- 4 espacios, nunca tabulaciones. Con tabs cada editor muestra un ancho distinto y el código se ve desalineado.

Braces (llaves)
- La llave { de clases y métodos va sola en la línea siguiente; la de if y foreach va en la misma línea.
- Siempre usar llaves, aunque el bloque tenga una sola línea. if ($x) hacerAlgo(); es propenso a errores cuando alguien agrega una segunda línea. En la prueba, Pint agregó las llaves automáticamente.

Spacing (espacios)
- if ( con espacio, operadores con espacio a cada lado ($stock > 0) y espacio después de cada coma.
- Sin espacio antes de los dos puntos del tipo de retorno: ): View. Pint quitó el espacio de ) : View.
- La concatenación con punto va sin espacios: 'Product '.$name. Parece raro, pero es el estilo oficial de Laravel y Pint lo aplica siempre.

Strings (cadenas)
- Comillas simples, como exigen las reglas del curso. En vez de "Hola $nombre" se concatena: 'Hola '.$nombre. Pint cambió "title" por 'title'.

Arrays (arreglos)
- [] en lugar de array(), que es sintaxis vieja; Pint lo cambia.
- Si el arreglo ocupa varias líneas, un elemento por línea y coma al final del último. Así, al agregar un elemento, Git solo marca una línea cambiada.

Imports (importaciones)
- Un use por línea, en orden alfabético y sin imports que no se usan. En la prueba, Pint ordenó App\Models\Product antes de Illuminate\View\View y borró Request, que no se usaba.

Blank lines (líneas en blanco)
- Una línea entre métodos y una antes del return; nunca dos seguidas ni justo después de abrir una clase o un método. En la prueba, Pint quitó las líneas dobles.

Objects (objetos)
- new Product sin paréntesis si no recibe argumentos. Es regla del preset de Laravel; Pint cambió new Product() por new Product.

Comments (comentarios)
- En inglés y solo para explicar el porqué. El código comentado se borra, porque Git ya guarda la historia. Los modelos llevan su bloque PHPDoc de atributos.

Naming format (formato de nombres)
- La tabla resume cómo se escribe cada cosa: PascalCase para clases, camelCase para métodos y variables, snake_case para tablas, columnas y claves de idioma, y entity.action para nombres de rutas.
- Las vistas van en una carpeta en minúscula y singular, y cada archivo se llama igual que el método del controlador.

Blade views (vistas Blade)
- Pint no toca los archivos .blade.php, por eso esta parte es manual.
- 4 espacios, una directiva por línea, @if ( con espacio y cada @endif alineado con su @if. Así se ve rápido dónde abre y cierra cada bloque.
- {{ $var }} con espacios internos y comillas dobles en los atributos HTML, que es lo estándar en HTML.
- Clases de Bootstrap en lugar de style="...", para que el diseño sea consistente y reutilizable (DRY).

Using Laravel Pint

What is / Why (qué es y por qué)
- Pint es el formateador oficial de Laravel: reescribe espacios, llaves, comillas e imports, pero nunca cambia lo que hace el código.
- Sirve para que todos escriban igual sin memorizar reglas, para que las revisiones se enfoquen en lo importante y para que los commits no mezclen cambios reales con cambios de formato.

Installation (instalación)
- Ya viene en composer.json como dependencia de desarrollo. Con composer install queda en vendor/bin/pint. Por eso no hay que instalar nada aparte, como decías.

Configuration (configuración)
- No usamos pint.json. Sin ese archivo, Pint usa el preset laravel, que es justo el estilo que queremos.

Commands (comandos)
- pint: formatea todo el proyecto.
- pint archivo: formatea solo ese archivo o carpeta.
- --dirty: solo los archivos que modificaste y aún no has commiteado. Es el más útil antes de un commit.
- --diff=main: solo lo que cambió en tu rama desde que salió de main.
- --test: no cambia nada, solo avisa qué archivos están mal. Sirve para verificar antes del PR y para que el arquitecto revise.
- -v: formatea y además muestra qué cambió.
- En Windows la ruta usa barra invertida: vendor\bin\pint.

Workflow (flujo de trabajo)
- Antes de cada commit: pint.
- Antes de abrir el PR: pint --test, que no debe listar ningún archivo.
- En la revisión: el arquitecto corre pint --test y rechaza el PR si falla. Esto conecta con la regla del enunciado de remitir al compañero a la documentación.

Reading the output (leer la salida)
- Pint lista cada archivo corregido y las reglas que aplicó. Por ejemplo, single_quote significa que cambió comillas dobles por simples y ordered_imports que ordenó los use.
- Con --test, si no lista archivos, todo está bien.

Example (ejemplo)
- Es el resultado real de la prueba en el repo. En el "antes" hay 20 problemas: array(), comillas dobles, imports desordenados y uno sin usar, llaves mal puestas, if sin llaves, espacios de más y de menos, líneas dobles. El "después" es lo que Pint dejó.

What Pint does not do (lo que Pint no hace)
- No revisa Blade, nombres, inglés, $viewData, getters/setters ni Form Requests. Eso lo revisa el arquitecto con la guía manual y las Programming Rules.

Troubleshooting (problemas comunes)
- "No such file": no se ha corrido composer install.
- "Permission denied": el archivo no tiene permiso de ejecución; php vendor/bin/pint lo ejecuta igual.
- "Cambió archivos que no toqué": usar --dirty para formatear solo tus cambios.