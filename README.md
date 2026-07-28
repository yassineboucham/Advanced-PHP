# Advanced-PHP

A learning roadmap and reference guide for mastering PHP — starting from the fundamentals. This README covers **Step 1: Learn PHP Basics**, with detailed explanations and examples for every core concept.

---

## Table of Contents

1. [Variables and Data Types](#1-variables-and-data-types)
2. [Operators](#2-operators)
3. [if / else / switch](#3-if--else--switch)
4. [Loops (for, while, foreach)](#4-loops-for-while-foreach)
5. [Arrays](#5-arrays)
6. [Functions](#6-functions)
7. [String Functions](#7-string-functions)
8. [Include and Require](#8-include-and-require)

---

## 1. Variables and Data Types

### Variables
In PHP, a variable starts with a `$` sign, followed by the variable name. PHP is a **loosely typed language** — you don't need to declare a variable's type; it's determined automatically based on the value assigned.

```php
<?php
$name = "Yassine";     // string
$age = 22;             // integer
$price = 19.99;        // float
$isStudent = true;     // boolean
```

**Naming rules:**
- Must start with a letter or underscore (`_`), not a number.
- Can only contain letters, numbers, and underscores (`a-z`, `A-Z`, `0-9`, `_`).
- Variable names are **case-sensitive** (`$name` and `$Name` are different).

### Data Types
PHP supports several data types:

| Type | Description | Example |
|------|-------------|---------|
| `String` | Text data | `"Hello World"` |
| `Integer` | Whole numbers | `42`, `-7` |
| `Float` (Double) | Decimal numbers | `3.14` |
| `Boolean` | True or false | `true`, `false` |
| `Array` | Collection of values | `[1, 2, 3]` |
| `Object` | Instance of a class | `new Person()` |
| `NULL` | Represents no value | `null` |

You can check a variable's type using `gettype()` or `var_dump()`:

```php
<?php
$x = 10;
echo gettype($x);   // "integer"
var_dump($x);        // int(10)
```

### Type Casting
You can convert between types manually:

```php
<?php
$str = "100";
$num = (int) $str;   // 100 (integer)
$float = (float) "5.5"; // 5.5
```

---

## 2. Operators

Operators are symbols that perform operations on variables and values.

### Arithmetic Operators
```php
<?php
$a = 10; $b = 3;
echo $a + $b; // 13 (addition)
echo $a - $b; // 7  (subtraction)
echo $a * $b; // 30 (multiplication)
echo $a / $b; // 3.33 (division)
echo $a % $b; // 1  (modulus - remainder)
echo $a ** $b; // 1000 (exponentiation)
```

### Assignment Operators
```php
<?php
$x = 5;
$x += 3;  // $x = $x + 3  → 8
$x -= 2;  // $x = $x - 2  → 6
$x *= 4;  // $x = $x * 4  → 24
$x /= 2;  // $x = $x / 2  → 12
```

### Comparison Operators
```php
<?php
$a = "5"; $b = 5;
var_dump($a == $b);   // true  (equal value)
var_dump($a === $b);  // false (equal value AND type)
var_dump($a != $b);   // false
var_dump($a !== $b);  // true
var_dump(10 > 5);     // true
var_dump(10 <= 5);    // false
```

**Note:** Always prefer `===` and `!==` over `==` and `!=` to avoid unexpected type-juggling bugs.

### Logical Operators
```php
<?php
$a = true; $b = false;
var_dump($a && $b); // false (AND)
var_dump($a || $b); // true  (OR)
var_dump(!$a);      // false (NOT)
```

### Increment/Decrement Operators
```php
<?php
$x = 5;
$x++;  // 6
$x--;  // 5
++$x;  // pre-increment
```

---

## 3. if / else / switch

### if / else
Used for conditional logic — running code only when a condition is true.

```php
<?php
$age = 18;

if ($age >= 18) {
    echo "You are an adult.";
} elseif ($age >= 13) {
    echo "You are a teenager.";
} else {
    echo "You are a child.";
}
```

### Ternary operator (shorthand if/else)
```php
<?php
$status = ($age >= 18) ? "Adult" : "Minor";
```

### Null coalescing operator
```php
<?php
$username = $_GET['user'] ?? "Guest"; // uses "Guest" if 'user' isn't set
```

### switch
Useful when comparing one variable against many possible values.

```php
<?php
$day = "Monday";

switch ($day) {
    case "Monday":
        echo "Start of the work week.";
        break;
    case "Friday":
        echo "Almost the weekend!";
        break;
    default:
        echo "Just another day.";
}
```

**Important:** Don't forget `break;` — without it, PHP will "fall through" and execute the next case too.

---

## 4. Loops (for, while, foreach)

### for loop
Best when you know exactly how many times you need to loop.

```php
<?php
for ($i = 0; $i < 5; $i++) {
    echo "Number: $i <br>";
}
```

### while loop
Runs as long as a condition remains true.

```php
<?php
$i = 0;
while ($i < 5) {
    echo "Count: $i <br>";
    $i++;
}
```

### do...while loop
Similar to `while`, but always executes the block **at least once**.

```php
<?php
$i = 0;
do {
    echo "Value: $i <br>";
    $i++;
} while ($i < 5);
```

### foreach loop
Designed specifically for iterating over arrays.

```php
<?php
$fruits = ["Apple", "Banana", "Cherry"];

foreach ($fruits as $fruit) {
    echo $fruit . "<br>";
}

// With key => value (associative arrays)
$prices = ["Apple" => 2, "Banana" => 1, "Cherry" => 5];

foreach ($prices as $name => $price) {
    echo "$name costs $$price <br>";
}
```

### break and continue
```php
<?php
for ($i = 0; $i < 10; $i++) {
    if ($i == 5) break;     // stops the loop entirely
    if ($i == 2) continue;  // skips this iteration
    echo $i . " ";
}
```

---

## 5. Arrays

Arrays store multiple values in a single variable.

### Indexed Arrays
```php
<?php
$colors = ["Red", "Green", "Blue"];
echo $colors[0]; // "Red"
$colors[] = "Yellow"; // add new element at the end
```

### Associative Arrays
Use named keys instead of numeric indexes.

```php
<?php
$person = [
    "name" => "Yassine",
    "age" => 22,
    "city" => "Marrakech"
];
echo $person["name"]; // "Yassine"
```

### Multidimensional Arrays
Arrays containing other arrays.

```php
<?php
$students = [
    ["name" => "Ali", "grade" => 15],
    ["name" => "Sara", "grade" => 18]
];

echo $students[1]["name"]; // "Sara"
```

### Useful Array Functions
```php
<?php
$nums = [3, 1, 4, 1, 5];

count($nums);        // 5 - number of elements
sort($nums);          // sorts ascending
rsort($nums);         // sorts descending
array_push($nums, 9); // adds element to end
array_pop($nums);     // removes last element
array_merge($a, $b);  // combines two arrays
in_array(4, $nums);   // checks if value exists
array_search(4, $nums); // finds key of a value
array_map(fn($n) => $n * 2, $nums); // applies function to each element
array_filter($nums, fn($n) => $n > 2); // filters by condition
```

---

## 6. Functions

Functions let you group reusable blocks of code.

### Basic Function
```php
<?php
function greet($name) {
    return "Hello, $name!";
}

echo greet("Yassine"); // "Hello, Yassine!"
```

### Default Parameter Values
```php
<?php
function greet($name = "Guest") {
    return "Hello, $name!";
}
echo greet(); // "Hello, Guest!"
```

### Type Declarations (Type Hinting)
```php
<?php
function add(int $a, int $b): int {
    return $a + $b;
}
echo add(4, 5); // 9
```

### Variable Scope
Variables declared inside a function are **local** by default and not accessible outside it.

```php
<?php
$x = 10;

function showX() {
    global $x; // access the outer/global variable
    echo $x;
}
```

### Anonymous Functions & Arrow Functions
```php
<?php
$square = function($n) {
    return $n * $n;
};
echo $square(4); // 16

// Arrow function (PHP 7.4+)
$square2 = fn($n) => $n * $n;
```

---

## 7. String Functions

PHP has many built-in functions for working with strings.

```php
<?php
$str = "Hello World";

strlen($str);           // 11 - length of string
strtoupper($str);       // "HELLO WORLD"
strtolower($str);       // "hello world"
ucfirst("hello");       // "Hello" - capitalize first letter
ucwords("hello world"); // "Hello World" - capitalize each word

str_replace("World", "PHP", $str); // "Hello PHP"
substr($str, 0, 5);      // "Hello" - extract part of string
trim("  Hello  ");       // "Hello" - removes whitespace

strpos($str, "World");   // 6 - position of substring
str_contains($str, "World"); // true (PHP 8+)

explode(" ", $str);      // ["Hello", "World"] - string to array
implode("-", ["a","b"]); // "a-b" - array to string

str_repeat("ab", 3);     // "ababab"
number_format(1234.5678, 2); // "1,234.57"
```

### String Concatenation
```php
<?php
$first = "Yassine";
$last = "Boucham";
$full = $first . " " . $last; // "Yassine Boucham"

// Or using string interpolation
$full2 = "$first $last";
```

---

## 8. Include and Require

These statements let you insert the content of one PHP file into another — essential for organizing code into reusable pieces (headers, footers, config files, etc.).

### include
```php
<?php
include 'header.php';
echo "Main content here";
include 'footer.php';
```
If the file is missing, PHP throws a **warning** but continues executing the script.

### require
```php
<?php
require 'config.php';
```
If the file is missing, PHP throws a **fatal error** and stops execution immediately. Use `require` for files your script absolutely cannot run without (like database configs).

### include_once / require_once
Ensures the file is only included **one time**, even if called multiple times — prevents redeclaration errors (e.g. functions/classes defined twice).

```php
<?php
require_once 'functions.php';
```

### Practical Example
```php
// config.php
<?php
$dbHost = "localhost";
$dbName = "my_database";
```

```php
// index.php
<?php
require_once 'config.php';
echo "Connecting to $dbName on $dbHost";
```

| Statement | Missing File Behavior | Repeats Allowed |
|-----------|----------------------|-----------------|
| `include` | Warning (continues) | Yes |
| `require` | Fatal error (stops) | Yes |
| `include_once` | Warning (continues) | No (once only) |
| `require_once` | Fatal error (stops) | No (once only) |

---

## Practice Checklist

- [ ] Declare variables of each data type and print their types
- [ ] Write a script using every category of operator
- [ ] Build a grading system using if/else and switch
- [ ] Loop through numbers 1–100 and print only even numbers
- [ ] Create and manipulate an associative array of student records
- [ ] Write 3 custom functions with default parameters and return types
- [ ] Use 10 different string functions on a sample sentence
- [ ] Split a project into `config.php`, `functions.php`, and `index.php` using `require_once`

---

## Next Steps

Once comfortable with these basics, the next steps in this roadmap typically include:
- Object-Oriented PHP (classes, objects, inheritance)
- Working with forms and superglobals (`$_GET`, `$_POST`, `$_SESSION`)
- Connecting to a MySQL database with PDO or MySQLi
- Error handling and exceptions
- Composer and PHP frameworks (Laravel, Symfony)

---

*Maintained by [Yassine Boucham](https://github.com/yassineboucham)*