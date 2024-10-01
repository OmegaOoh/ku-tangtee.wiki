## Javascript

1. Object and Arrays formatting

For Objects you should follow this example.

``` javascript
const car = {
    brand : "Honda",
    license : "BK2590"
}; 
```

For Arrays you should follow this example.

``` javascript
 const numbers = [1, 2, 3]; 
```

2. If / else statements formatting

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

3. Using JSDoc to write description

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

## Python

- Follow PEP8 convention

## Github rules

* No direct commit to main.
* Pull requests have to be approved and reviewed before merging.