<!DOCTYPE html>
<html lang="en">
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Copra Live Profit Calculator</title>
  <style>
    body { font-family: sans-serif; padding: 20px; max-width: 420px; margin: auto; background: #f4f7f5; }
    .card { background: white; padding: 20px; border-radius: 12px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
    label { display: block; margin-top: 14px; font-weight: bold; color: #333; font-size: 14px; }
    input, select { width: 100%; padding: 10px; margin-top: 5px; font-size: 16px; border: 1px solid #ccc; border-radius: 6px; box-sizing: border-box; }
    .row { display: flex; gap: 10px; align-items: center; }
    button { margin-top: 5px; padding: 10px 14px; background: #1976d2; color: white; border: none; border-radius: 6px; cursor: pointer; font-weight: bold; }
    button:hover { background: #1565c0; }
    .status { font-size: 12px; color: #555; margin-top: 4px; }
    .result { margin-top: 20px; padding: 15px; background: #e8f5e9; border-radius: 8px; }
    .loss { background: #ffebee; }
    .result p { margin: 8px 0; font-size: 16px; }
    .highlight { font-weight: bold; color: #2e7d32; font-size: 22px; }
    .loss .highlight { color: #c62828; }
  </style>
</head>
<body>
  <div class="card">
    <h2>🥥 Copra Live Profit Calculator</h2>

    <label>Bag Weight (Auto-set in kg)</label>
    <input type="number" id="bagWeight" value="51" oninput="calculate()">

    <label>Number of Copra Bags</label>
    <input type="number" id="bagCount" placeholder="Enter number of bags" oninput="calculate()">

    <label>Buying Cost per kg (₹ - Manual)</label>
    <input type="number" id="buyPrice" placeholder="Enter your buying cost/kg" oninput="calculate()">

    <label>Online Market Selling Price per kg (₹)</label>
    <div class="row">
      <input type="number" id="sellPrice" value="142.00" step="0.01" oninput="calculate()">
      <button type="button" onclick="fetchMarketPrice()">Fetch Live</button>
    </div>
    <div class="status" id="marketStatus">Source: Tamil Nadu Market Benchmark (Kangayam ₹142/kg)</div>

    <div class="result" id="resultBox">
      <p>Total Weight: <strong id="totalWeight">0 kg</strong></p>
      <p>Profit / kg: <strong id="profitPerKg">₹0.00</strong></p>
      <p>Total Profit: <span class="highlight" id="totalProfit">₹0</span></p>
    </div>
  </div>

  <script>
    // Replace with your free API key from data.gov.in (Resource ID: 9ef84268-d588-465a-a308-a864a43d0070)
    const DATA_GOV_API_KEY = "YOUR_FREE_DATA_GOV_API_KEY";
    const RESOURCE_ID = "9ef84268-d588-465a-a308-a864a43d0070";

    async function fetchMarketPrice() {
      const statusEl = document.getElementById('marketStatus');
      if (DATA_GOV_API_KEY === "YOUR_FREE_DATA_GOV_API_KEY") {
        statusEl.innerText = "⚠️ Add your free data.gov.in API key in the code to fetch live mandi rates.";
        return;
      }

      statusEl.innerText = "Fetching latest Tamil Nadu Copra rate...";
      const url = `https://data.gov.in{RESOURCE_ID}?api-key=${DATA_GOV_API_KEY}&format=json&filters[state]=Tamil Nadu&filters[commodity]=Copra&limit=5`;

      try {
        const response = await fetch(url);
        const data = await response.json();

        if (data.records && data.records.length > 0) {
          // Modal price from AGMARKNET is per Quintal (100 kg) -> divide by 100 for per kg
          const latestRecord = data.records[0];
          const pricePerKg = (parseFloat(latestRecord.modal_price) / 100).toFixed(2);
          document.getElementById('sellPrice').value = pricePerKg;
          statusEl.innerText = `Live Rate: ₹${pricePerKg}/kg (${latestRecord.market}, ${latestRecord.arrival_date})`;
          calculate();
        } else {
          statusEl.innerText = "No live copra arrivals reported today. Using manual/default price.";
        }
      } catch (error) {
        statusEl.innerText = "Network error fetching rate. Check internet or enter manually.";
      }
    }

    function calculate() {
      const weight = parseFloat(document.getElementById('bagWeight').value) || 0;
      const bags = parseFloat(document.getElementById('bagCount').value) || 0;
      const buyPrice = parseFloat(document.getElementById('buyPrice').value) || 0;
      const sellPrice = parseFloat(document.getElementById('sellPrice').value) || 0;

      const totalKg = weight * bags;
      const profitPerKg = sellPrice - buyPrice;
      const totalProfit = totalKg * profitPerKg;

      document.getElementById('totalWeight').innerText = totalKg.toLocaleString('en-IN') + ' kg';
      document.getElementById('profitPerKg').innerText = '₹' + profitPerKg.toFixed(2);
      document.getElementById('totalProfit').innerText = '₹' + totalProfit.toLocaleString('en-IN', { maximumFractionDigits: 2 });

      const resultBox = document.getElementById('resultBox');
      if (profitPerKg < 0) {
        resultBox.classList.add('loss');
      } else {
        resultBox.classList.remove('loss');
      }
    }
  </script>
</body>
</html>
