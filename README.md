
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Smart Average Calculator</title>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  padding: 25px;
  font-family: Arial, sans-serif;
  background: #10131c;
  color: white;
}
.container {
  max-width: 650px;
  margin: 40px auto;
  background: #1c2230;
  padding: 28px;
  border-radius: 18px;
}
h1 { color: #60e5a5; }
textarea {
  width: 100%;
  min-height: 130px;
  padding: 15px;
  border-radius: 10px;
  font-size: 17px;
}
button {
  width: 100%;
  padding: 15px;
  margin-top: 15px;
  background: #20c982;
  color: #07130d;
  border: none;
  border-radius: 9px;
  font-size: 17px;
  font-weight: bold;
}
.result {
  background: #101a20;
  padding: 20px;
  margin-top: 20px;
  border-radius: 12px;
}
.big {
  font-size: 38px;
  color: #60e5a5;
  font-weight: bold;
}
small { color: #b5c1d1; }
</style>
</head>
<body>
<div class="container">
  <h1>Smart Average Calculator</h1>
  <p>Enter any amount of numerical data.</p>

  <textarea id="numbers"
  placeholder="Example: 50, 60, 70, 80, 90"></textarea>

  <button onclick="calculate()">
    Calculate Average
  </button>

  <div class="result" id="result">
    <p>Your result will appear here.</p>
  </div>
</div>

<script>
function calculate() {
  const input = document.getElementById("numbers").value.trim();
  const result = document.getElementById("result");

  if (!input) {
    result.textContent = "Please enter numbers.";
    return;
  }

  const parts = input.split(/[,;\s]+/);
  const numbers = parts.map(Number);

  if (numbers.some(n => !Number.isFinite(n))) {
    result.textContent = "Invalid data. Enter numbers only.";
    return;
  }

  const total = numbers.reduce((a, b) => a + b, 0);
  const average = total / numbers.length;

  result.innerHTML = `
    <small>TOTAL VALUES</small>
    <h2>${numbers.length}</h2>

    <small>AVERAGE RESULT</small>
    <div class="big">${average.toFixed(2)}</div>

    <hr>
    <h3>Formula Used</h3>
    <p>Average = Sum of all values / Number of values</p>
    <p>${total} / ${numbers.length}
    = <b>${average.toFixed(2)}</b></p>
  `;
}
</script>
</body>
</html>
