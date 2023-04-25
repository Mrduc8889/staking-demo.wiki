Welcome to the staking-demo wiki!
<!DOCTYPE html>
<html>
<head>
 <title>BNB Staking</title>
 <meta charset="UTF-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
<body>
 <h1>BNB Staking</h1>
 <p>Stake your Binance Coin to earn rewards!</p>

 <form>
  <label for="amount">Enter amount of BNB to stake:</label><br>
  <input type="number" id="amount" name="amount" required><br>
  <label for="duration">Select staking duration:</label><br>
  <select id="duration" name="duration">
   <option value="7">7 days</option>
   <option value="14">14 days</option>
   <option value="30">30 days</option>
   <option value="60">60 days</option>
   <option value="90">90 days</option>
  </select><br>
  <input type="submit" value="Stake BNB">
 </form>

 <script>
  // Code to handle form submission and stake BNB
 </script>
</body>
</html>
/* Styles for BNB Staking page */

body {
 font-family: Arial, sans-serif;
}

form {
 margin-top: 20px;
}

label {
 font-weight: bold;
}

input[type="number"], select {
 padding: 10px;
 font-size: 16px;
 border-radius: 5px;
 border: none;
 box-shadow: 1px 1px 5px 0px rgba(0,0,0,0.1);
}

input[type="submit"] {
 margin-top: 10px;
 padding: 10px 20px;
 font-size: 18px;
 border-radius: 5px;
 border: none;
 background-color: #47d147;
 color: white;
 cursor: pointer;
 transition: background-color 0.3s ease;
}

input[type="submit"]:hover {
 background-color: #3ea23e;
}
// Code to handle form submission and stake BNB

const form = document.querySelector('form');
form.addEventListener('submit', (event) => {
 event.preventDefault();

 const amount = Number(document.querySelector('#amount').value);
 const duration = Number(document.querySelector('#duration').value);

 // TODO: Call Binance API to stake BNB for the user
 // ...

 // TODO: Show confirmation message to the user
 // ...
});
