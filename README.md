# currencyConverter
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <link rel="icon" href="favicon.png" type="image/png">

</head>

<body class="bg-yellow-300">
    <div class="box bg-pink-300 rounded-lg items-center mx-auto shadow-lg  p-4 m-4 h-130 w-130">
        <h1 class="text-4xl text-white-900 text-center">Currency Converter</h1>
        <div class="converter mx-auto items-center m-4 p-4 h-90 w-90">
            <input type="number" id="amount" placeholder="Amount"
                class="p-2 rounded border bg-white w-full mb-4">
            <select class="select1 p-2 rounded bg-white border border-gray-300 w-full mb-4">
                <option value="USD">USD - US Dollar</option>
                <option value="EUR">EUR - Euro</option>
                <option value="GBP">GBP - British Pound</option>
                <option value="INR">INR - Indian Rupee</option>
            </select>
            <select class="select2 rounded bg-white border border-gray-300 w-full mb-4">
                <option value="USD">USD - US Dollar</option>
                <option value="EUR">EUR - Euro</option>
                <option value="GBP">GBP - British Pound</option>
                <option value="INR">INR - Indian Rupee</option>
            </select>
            <button class="bg-blue-600 text-white px-4 py-2 rounded hover:bg-blue-500 w-full">Convert</button>
            <input id="result" class="text-white bg-gray-900 p-2 mt-4 w-full" placeholder="result"></input>
        </div>
    </div>
    <script>
        const convertButton = document.querySelector('button');
        const amountInput = document.getElementById('amount');
        const resultInput = document.getElementById('result');
        const fromCurrency = document.querySelector('.select1');
        const toCurrency = document.querySelector('.select2');
        fromCurrency.value = 'USD';
        toCurrency.value = 'INR';
        const exchange = async () => {
            const amount = parseFloat(amountInput.value);
            const from = fromCurrency.value;
            const to = toCurrency.value;
            const response = await fetch(`https://api.exchangerate-api.com/v4/latest/${from}`);
            const data = await response.json();
            console.log(data);
            const conversionRate = data.rates[to];
            const convertedAmount = amount * conversionRate;
            resultInput.value = convertedAmount;
            amountInput.value = '';
        };
        convertButton.addEventListener('click', exchange);
    </script>
</body>

</html>
