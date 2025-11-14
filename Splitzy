<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Monthly Salary Expenditure Guide</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f4f4f4;
            color: #333;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            background-color: #fff;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        h1, h2 {
            color: #0056b3;
            text-align: center;
        }
        .input-group {
            margin-bottom: 15px;
        }
        .input-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
        }
        .input-group input[type="number"] {
            width: calc(100% - 22px);
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 4px;
            font-size: 16px;
        }
        .input-group span {
            margin-left: 10px;
        }
        button {
            display: block;
            width: 100%;
            padding: 12px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 4px;
            font-size: 18px;
            cursor: pointer;
        }
        button:hover {
            background-color: #0056b3;
        }
        #results {
            margin-top: 30px;
            border-top: 1px solid #eee;
            padding-top: 20px;
        }
        #results ul {
            list-style: none;
            padding: 0;
        }
        #results ul li {
            background: #e9f7ff;
            padding: 10px;
            margin-bottom: 8px;
            border-radius: 4px;
            display: flex;
            justify-content: space-between;
        }
        .error-message {
            color: red;
            margin-top: 10px;
            text-align: center;
        }
    </style>
</head>

<body>
<div class="container">
    <h1>Monthly Salary Expenditure Guide</h1>

    <div class="input-group">
        <label for="monthlySalary">Your Monthly Net Salary ($):</label>
        <input type="number" id="monthlySalary" min="0" value="3000">
    </div>

    <h2>Expenditure Categories (Allocate percentages)</h2>

    <div class="input-group">
        <label>Housing:</label>
        <input type="number" id="housing" min="0" max="100" value="30"><span>%</span>
    </div>

    <div class="input-group">
        <label>Utilities:</label>
        <input type="number" id="utilities" min="0" max="100" value="10"><span>%</span>
    </div>

    <div class="input-group">
        <label>Food:</label>
        <input type="number" id="food" min="0" max="100" value="15"><span>%</span>
    </div>

    <div class="input-group">
        <label>Transportation:</label>
        <input type="number" id="transportation" min="0" max="100" value="10"><span>%</span>
    </div>

    <div class="input-group">
        <label>Savings & Investments:</label>
        <input type="number" id="savings" min="0" max="100" value="20"><span>%</span>
    </div>

    <div class="input-group">
        <label>Entertainment & Personal Care:</label>
        <input type="number" id="entertainment" min="0" max="100" value="10"><span>%</span>
    </div>

    <div class="input-group">
        <label>Other Expenses:</label>
        <input type="number" id="other" min="0" max="100" value="5"><span>%</span>
    </div>

    <button id="calc">Calculate Expenditure</button>

    <div id="results">
        <h2>Your Monthly Plan:</h2>
        <p id="totalAllocated"></p>
        <ul id="expenditureList"></ul>
        <p id="remainingBalance"></p>
        <div class="error-message" id="errorMessage"></div>
    </div>
</div>

<script>
"use strict";

/* Safely parse a number and fallback to zero */
function safeNum(val) {
    const num = parseFloat(val);
    return Number.isFinite(num) ? num : 0;
}

function calculateExpenditure() {
    const salary = safeNum(document.getElementById('monthlySalary').value);

    const percentages = {
        Housing: safeNum(document.getElementById('housing').value),
        Utilities: safeNum(document.getElementById('utilities').value),
        Food: safeNum(document.getElementById('food').value),
        Transportation: safeNum(document.getElementById('transportation').value),
        "Savings & Investments": safeNum(document.getElementById('savings').value),
        "Entertainment & Personal Care": safeNum(document.getElementById('entertainment').value),
        "Other Expenses": safeNum(document.getElementById('other').value)
    };

    const errorMessage = document.getElementById('errorMessage');
    errorMessage.textContent = "";

    if (salary <= 0) {
        errorMessage.textContent = "Please enter a valid positive salary.";
        return;
    }

    const resultsList = document.getElementById('expenditureList');
    resultsList.innerHTML = "";

    let totalPercentage = 0;

    for (const [category, pct] of Object.entries(percentages)) {
        if (pct < 0 || pct > 100) {
            errorMessage.textContent = "Percentages must be between 0–100.";
            return;
        }

        totalPercentage += pct;

        const amount = (salary * pct) / 100;

        const li = document.createElement('li');
        li.textContent = `${category}: $${amount.toFixed(2)} (${pct}%)`;
        resultsList.appendChild(li);
    }

    document.getElementById('totalAllocated').textContent =
        `Total Allocated: ${totalPercentage.toFixed(2)}%`;

    const remaining = salary - (salary * totalPercentage / 100);

    document.getElementById('remainingBalance').textContent =
        `Remaining Balance: $${remaining.toFixed(2)}`;

    if (totalPercentage > 100) {
        errorMessage.textContent = `Warning: Your allocations exceed 100% by ${(totalPercentage - 100).toFixed(2)}%.`;
    } else if (totalPercentage < 100) {
        errorMessage.textContent =
            `Info: You have $${remaining.toFixed(2)} (${(100 - totalPercentage).toFixed(2)}%) unallocated.`;
    }
}

document.getElementById("calc").addEventListener("click", calculateExpenditure);
document.addEventListener("DOMContentLoaded", calculateExpenditure);
</script>
</body>
</html>
