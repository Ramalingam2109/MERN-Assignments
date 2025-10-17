1.	What is Java Script? 

-	JavaScript is a high-level programming language primarily used for creating dynamic and interactive web-content. It enables client-side scripting to manipulate web elements.
-	Handle User interactions, and communicate with servers asynchronously.

2.	Variables and types in JS 

-	Declare a variable named `userAge` and assign it a numerical value representing someone's age.
-	Declare another variable named `userName` and assign it a string value representing a person's name.
-	Output both variables using `console.log () `.


        let userAge = 25;
        let userName = "John Doe";

        console.log(userAge);  // Output: 25
        console.log(userName); // Output: John Doe

3. Comments in JavaScript
/*
This function calculates the area of a rectangle.
It takes two parameters: length and width.
It returns the product of length and width.
*/

4.Operations
let num1 = 15;
let num2 = 3;

let addition = num1 + num2;
let subtraction = num1 - num2;
let multiplication = num1 * num2;
let division = num1 / num2;

console.log("Addition:", addition);           // Output: 18
console.log("Subtraction:", subtraction);     // Output: 12
console.log("Multiplication:", multiplication); // Output: 45
console.log("Division:", division);           // Output: 5

5. Data types 
// String - represents textual data
let message = "Hello, World!";

// Number - represents numerical values (both integer and floating-point)
let score = 95.5;

// Boolean - represents true or false values
let isLoggedIn = true;

// Array - represents a collection of elements
let fruits = ["apple", "banana", "orange"];

console.log("String:", message);     // Output: Hello, World!
console.log("Number:", score);       // Output: 95.5
console.log("Boolean:", isLoggedIn); // Output: true
console.log("Array:", fruits);       // Output: ["apple", "banana", "orange"]

6. Functions in JavaScript
javascript
function greetUser(name) {
    return "Hello, " + name + "! Welcome to our website!";
}

let greeting = greetUser("Alice");
console.log(greeting); // Output: Hello, Alice! Welcome to our website!
7. if Else in JavaScript
javascript
let temperature = 28;

if (temperature > 30) {
    console.log("It's a hot day! Stay hydrated.");
} else {
    console.log("The weather is pleasant today.");
}
// Output: The weather is pleasant today.
8. FOR LOOP
javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
// Output:
// 1
// 2
// 3
// 4
// 5
9. Loose vs Strict Equality
Loose Equality (==)
Performs type coercion before comparison, meaning it converts values to the same type before checking equality.

Strict Equality (===)
Requires both value and type to be the same, without type conversion.

javascript
// Loose Equality Examples
console.log(5 == "5");    // true (string "5" is converted to number 5)
console.log(1 == true);   // true (boolean true is converted to number 1)
console.log(0 == false);  // true (boolean false is converted to number 0)
console.log(null == undefined); // true

// Strict Equality Examples
console.log(5 === "5");   // false (different types: number vs string)
console.log(1 === true);  // false (different types: number vs boolean)
console.log(0 === false); // false (different types: number vs boolean)
console.log(null === undefined); // false (different types)