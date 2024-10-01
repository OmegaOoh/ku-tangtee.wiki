## Javascript

### 1. Naming conventions
   * Using all **UPPERCASE** in descriptive word for **Constant**.
   * Using Pascal case in **Class** name declaration.
   * Using Camel case in **Variable** and **Function** declaration.

``` javascript
// camelCase for Variable and Function
let myVariable = 10;
function calculateSquareArea(length){
    return length * length;
}

// PascalCase for Class name
class MyClass{
    constructor(name){
        this.name = name;
    }
}

// UPPERCASE for Constant
const MAXIMUM_LENGTH = 1000000;
const MINIMUM_LENGTH = 0;
```

### 2. Object and Arrays formatting

For Objects you should follow this example.

``` javascript
const car = {
    brand : 'Honda',
    license : 'BK2590'
}; 
```

For Arrays you should follow this example.

``` javascript
 const numbers = [1, 2, 3]; 
```

### 3. If / else statements formatting

Single if / else

``` javascript
if (condition) {
    // Code to execute if condition is true
} else {
    // Code to execute if condition is false
}
```

Nested if / else

``` javascript
if (condition1) {
    if (condition2) {
        // Code to execute if both if conditions are true
    } else {
        // Code to execute when outer if condition is true and the inner if condition is false
    }
} else {
    // Code to execute when outer if condition is false
}
```

Avoid many nested if conditions because it will lead to deep indentation and it will be hard to read.

### 4. Using JSDoc to write description

``` javascript
/**
 * Calculates the sum of two numbers.
 * @param {number} a The first number.
 * @param {number} b The second number.
 * @returns {number} The sum of the two numbers.
 */
function add(a, b) {
    return a + b;
}
```

### 5. String Quoting

We prefer to use single quotes than double quotes.

* Correct Usage.

``` javascript
const greeting = 'Hello, World!'; // Correct: Single quotes
const message = 'It\'s a great day!'; // Correct: Escaped single quote
const htmlString = '<div>Hello!</div>'; // Correct: Double quotes for HTML
```

* Incorrect Usage.

``` javascript
const wrongGreeting = "Hello, World!"; // Incorrect: Prefer single quotes
const wrongMessage = "It's a great day!"; // Incorrect: Prefer single quotes or escape
const wrongHtmlString = '<div>Hello!</div>'; // Incorrect: Double quotes for HTML not necessary
```

### 6. Run JSHint

* Run JSHint by using configuration file ```.jshintrc```

## Python

- Follow PEP8 convention

## Github rules

* No direct commit to main.
* Pull requests have to be approved and reviewed before merging.