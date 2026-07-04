**Question: Calculate Interest with JavaScript**

In this exercise, you will create a simple program to calculate the interest amount based on a principal amount and an interest rate. You will work with two files: `index.js` and `finance.js`.

**Step 1: Set up `finance.js`**

First, create a file named `finance.js`. This file should export a function called `calculateInterest` that takes two arguments: `principal` and `rate`. The function will calculate the interest amount by multiplying the principal by the rate. Here is the code you need to add to `finance.js`:

```javascript
function calculateInterest(principal, rate) {
  return principal * rate;
}

module.exports = calculateInterest;
```

**Step 2: Modify `index.js`**

Next, modify the `index.js` file to use the `calculateInterest` function from `finance.js`. You will need to require the `finance.js` module, define variables for the principal amount and the interest rate, and then call `calculateInterest` with these variables. Finally, output the result to the console. Your `index.js` should look like this:

```javascript
const calculateInterest = require('./finance.js');

const principal = 1000; // Principal amount
const rate = 0.05; // Interest rate
const interestAmount = calculateInterest(principal, rate);
console.log(`The interest amount of ${principal} with interest rate of ${rate} is ${interestAmount}`);
```

**Expected Output**

When you run `index.js`, the console should display the following output:

```
The interest amount of 1000 with interest rate of 0.05 is 50
```

**Task**

- Implement the `calculateInterest` function in `finance.js`.
- Modify `index.js` to calculate and output the interest amount.
- Ensure your program produces the expected output.
