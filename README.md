EX-6 Design of a Standard Calculator

AIM:

To design a web application for a standard calculator with minimum five operations using JavaScript.

AIM:
To design a web application for a standard calculator with minimum of five operations using JavaScript.

DESIGN STEPS:

Step 1:
Clone the github repository.

Step 2:
Change settings.py file to allow request from all hosts.

Step 3:
Use CSS to create attractive colors.

Step 4:
Write a JavaScript program to implement five different operations.

Step 5:
Validate the HTML and CSS code.

Step 6:
Publish the website in Localhost.

PROGRAM :
~~~~

<!DOCTYPE html>
<html>
<head>
    <title>Standard Calculator</title>

    <style>
        body {
            text-align: center;
            font-family: Arial;
            background-color: lightblue;
        }

        .calculator {
            background-color: white;
            width: 300px;
            margin: 50px auto;
            padding: 20px;
            border: 2px solid black;
        }

        input, select, button {
            padding: 10px;
            margin: 8px;
            width: 80%;
        }

        button {
            background-color: green;
            color: white;
            border: none;
        }
    </style>
</head>

<body>

    <div class="calculator">

        <h2>Standard Calculator</h2>

        <input type="number" id="num1" placeholder="Enter first number">

        <input type="number" id="num2" placeholder="Enter second number">

        <select id="operator">
            <option value="+">Addition (+)</option>
            <option value="-">Subtraction (-)</option>
            <option value="*">Multiplication (*)</option>
            <option value="/">Division (/)</option>
            <option value="%">Modulus (%)</option>
            <option value="**">Power (**)</option>
        </select>

        <button onclick="calculate()">Calculate</button>

        <h3 id="result">Result:</h3>

    </div>

    <script>

        function calculate() {

            var a = Number(document.getElementById("num1").value);
            var b = Number(document.getElementById("num2").value);

            var op = document.getElementById("operator").value;
            var result;

            if (op == "+") {
                result = a + b;
            }
            else if (op == "-") {
                result = a - b;
            }
            else if (op == "*") {
                result = a * b;
            }
            else if (op == "/") {
                if (b == 0) {
                    result = "Cannot divide by zero";
                }
                else {
                    result = a / b;
                }
            }
            else if (op == "%") {
                result = a % b;
            }
            else if (op == "**") {
                result = a ** b;
            }

            document.getElementById("result").innerHTML =
                "Result: " + result;
        }

    </script>

</body>
</html>

~~~~

OUTPUT:
<img width="967" height="727" alt="Screenshot 2026-12-17 225304" src="https://github.com/user-attachments/assets/2718199e-3e72-43a1-9449-26cd6104a639" />


RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.
