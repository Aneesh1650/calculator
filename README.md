# Ex.No:06 JavaScript Calculator
## Date:13/12/2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM:

### `index.html`
```html
<!DOCTYPE html>
<html>
<head>
    <title>Calculator - ANEESH R</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <div class="calculator">
            <div class="screen">
                <div id="expression"></div>
                <div id="result">0</div>
            </div>

            <div class="buttons">
                <button class="btn clear span-two" onclick="clearScreen()">C</button>
                <button class="btn del" onclick="deleteChar()">DEL</button>
                <button class="btn op" onclick="appendValue('÷')">÷</button>

                <button class="btn" onclick="appendValue('7')">7</button>
                <button class="btn" onclick="appendValue('8')">8</button>
                <button class="btn" onclick="appendValue('9')">9</button>
                <button class="btn op" onclick="appendValue('×')">×</button>

                <button class="btn" onclick="appendValue('4')">4</button>
                <button class="btn" onclick="appendValue('5')">5</button>
                <button class="btn" onclick="appendValue('6')">6</button>
                <button class="btn op" onclick="appendValue('−')">−</button>

                <button class="btn" onclick="appendValue('1')">1</button>
                <button class="btn" onclick="appendValue('2')">2</button>
                <button class="btn" onclick="appendValue('3')">3</button>
                <button class="btn op" onclick="appendValue('+')">+</button>

                <button class="btn span-two" onclick="appendValue('0')">0</button>
                <button class="btn" onclick="appendValue('.')">.</button>
                <button class="btn equal" onclick="calculate()">=</button>
            </div>
        </div>
        <p class="footer">Designed by ANEESH R (26019673)</p>
    </div>

    <script src="script.js"></script>
</body>
</html>
```

### `style.css`
```css
body {
    font-family: Arial, sans-serif;
    background-color: #f1f4f8;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.container {
    text-align: center;
}

.calculator {
    background-color: #1e2533;
    padding: 20px;
    border-radius: 16px;
    width: 300px;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
}

.screen {
    background-color: #141923;
    color: white;
    padding: 15px;
    border-radius: 10px;
    text-align: right;
    margin-bottom: 18px;
    min-height: 65px;
}

#expression {
    color: #9aa5b4;
    font-size: 16px;
    min-height: 22px;
}

#result {
    font-size: 32px;
    font-weight: bold;
    margin-top: 5px;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

.btn {
    padding: 16px;
    font-size: 18px;
    font-weight: bold;
    border: none;
    border-radius: 8px;
    background-color: #2e3748;
    color: white;
    cursor: pointer;
}

.span-two {
    grid-column: span 2;
}

.clear {
    background-color: #eb4d4b;
}

.del {
    background-color: #f0932b;
}

.op {
    background-color: #3478f6;
}

.equal {
    background-color: #10ac84;
}

.footer {
    margin-top: 15px;
    color: #333;
    font-size: 14px;
}
```

### `script.js`
```javascript
let expression = "";

function appendValue(val) {
    expression += val;
    document.getElementById("expression").innerText = expression;
}

function clearScreen() {
    expression = "";
    document.getElementById("expression").innerText = "";
    document.getElementById("result").innerText = "0";
}

function deleteChar() {
    expression = expression.slice(0, -1);
    document.getElementById("expression").innerText = expression;
}

function calculate() {
    try {
        let formatted = expression.replace(/×/g, "*").replace(/÷/g, "/").replace(/−/g, "-");
        let answer = eval(formatted);

        if (!isFinite(answer)) {
            document.getElementById("result").innerText = "Cannot divide by 0";
        } else {
            document.getElementById("result").innerText = answer;
        }
    } catch (error) {
        document.getElementById("result").innerText = "Invalid Input";
    }
}
```



## OUTPUT
<img width="2688" height="1512" alt="FWAD EXP 6" src="https://github.com/user-attachments/assets/823f0a69-3364-4180-ad56-b48fb63fad5e" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


