# PHP Basics

A set of small, runnable PHP scripts that cover the core language, one topic per file. I wrote them as a structured refresher on PHP fundamentals before moving on to frameworks (Symfony and Laravel). Each file is short, self-contained and can be run on its own in the terminal or the browser.

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?style=flat-square&logo=php&logoColor=white)
![Topics](https://img.shields.io/badge/topics-18-blue?style=flat-square)
[![PHP CI](https://github.com/osamaayub/php-basics/actions/workflows/php.yml/badge.svg)](https://github.com/osamaayub/php-basics/actions/workflows/php.yml)

---

## Topics

| File | What it covers |
| --- | --- |
| `index.php` | Hello world inside an HTML page |
| `variables.php` | Declaring variables, naming rules and output with `echo` |
| `dataTypes.php` | Scalar and compound types, plus string helpers: `strlen`, `str_word_count`, `strrev`, `strpos`, `str_replace` |
| `strings.php` | Substrings and slicing with `substr`, including negative offsets |
| `numbers.php` | Integers and floats, `PHP_INT_MAX`, type checks (`is_int`, `is_float`, `is_nan`, `is_finite`) and casting |
| `math.php` | Built-in math functions: `pi`, `min`, `max`, `abs`, `sqrt`, `round` and `rand` |
| `constants.php` | Defining constants with `define()` |
| `operators.php` | Arithmetic, assignment, comparison (including `===` and the spaceship `<=>`), logical and string operators |
| `conditionals.php` | `if` and `else` blocks and the ternary operator |
| `switch.php` | `switch` statements |
| `loops.php` | `while`, `do...while`, `for` and `foreach` |
| `Functions.php` | Defining functions, arguments, default values and return values |
| `scopes.php` | Global, local and `static` variable scope |
| `Arrays.php` | Indexed and associative arrays, `array_push`, `array_splice` and iteration |
| `2dArrays.php` | Multidimensional arrays and nested loops |
| `superglobals.php` | `$_SERVER`, `$_POST` and `$_REQUEST`, with a form that escapes input using `htmlspecialchars` |
| `regex.php` | Regular expressions with `preg_match` and `preg_match_all` |
| `class.php` | Classes, constructors, properties and methods |

The two `Laravel*.docx` files are my notes from starting Laravel.

## Running the examples

Requirements: PHP 8 or newer.

**In the terminal** (good for scripts that only print text):

```bash
git clone https://github.com/osamaayub/php-basics.git
cd php-basics
php loops.php
```

**In the browser** (needed for `superglobals.php`, which submits a form):

```bash
php -S localhost:8000
```

Then open `http://localhost:8000/superglobals.php`, or any other file by name.

## What I'd do differently in production code

These scripts are teaching examples. In real projects I follow a stricter setup:

- `declare(strict_types=1);` with typed parameters, return types and typed properties
- PSR-12 code style and PSR-4 autoloading through Composer, with classes in their own files
- No mixing of HTML and logic. Templates go through a view layer such as Twig or Blade.
- Input validated and output escaped by default, with prepared statements for any database access
- PHPUnit tests and static analysis with PHPStan, run in CI

## Repository notes

- **CI:** GitHub Actions (`.github/workflows/php.yml`) runs on every push and pull request. On PHP 8.2, 8.3 and 8.4 it syntax-checks every file with `php -l`, then runs each script and fails if any warning or error is printed.
- The `.idea/` folder is editor configuration and can be added to `.gitignore`.

## Author

**Osama Ayub**, Full-Stack Software Engineer

- Portfolio: [osamaayubdev.vercel.app](https://osamaayubdev.vercel.app)
- GitHub: [@osamaayub](https://github.com/osamaayub)
- LinkedIn: [osama-ayub](https://www.linkedin.com/in/osama-ayub/)
