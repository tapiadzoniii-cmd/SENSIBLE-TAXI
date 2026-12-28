
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SENSIBLE TAXI</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: #f3f5f8;
      color: #172033;
    }
    .container {
      max-width: 480px;
      min-height: 100vh;
      margin: auto;
      padding: 28px 20px;
    }
    header { text-align: center; margin: 35px 0; }
    .logo { font-size: 29px; font-weight: 800; letter-spacing: 1px; }
    .logo span { color: #e6a400; }
    .tagline { color: #687386; font-size: 14px; margin-top: 10px; }
    .card {
      background: white;
      border-radius: 20px;
      padding: 24px;
      box-shadow: 0 8px 30px rgba(20,30,50,.07);
    }
    h2 { margin: 0 0 22px; font-size: 21px; }
    label { display: block; font-size: 13px; font-weight: bold; margin: 17px 0 8px; }
    input {
      width: 100%;
      padding: 15px;
      border: 1px solid #dce1e9;
      border-radius: 10px;
      font-size: 16px;
    }
    button {
      width: 100%;
      border: 0;
      border-radius: 12px;
      padding: 16px;
      margin-top: 22px;
      background: #f0b323;
      color: #172033;
      font-size: 16px;
      font-weight: bold;
      cursor: pointer;
    }
    .note { text-align: center; color: #7a8494; font-size: 12px; margin-top: 20px; }
    #message { margin-top: 18px; line-height: 1.5; font-size: 14px; }
  </style>
</head>
<body>
  <main class="container">
    <header>
      <div class="logo">SENSIBLE <span>TAXI</span></div>
      <div class="tagline">A ride at a fixed price, no surprises!</div>
    </header>

    <section class="card">
      <h2>Book your ride</h2>

      <label for="from">PICK-UP LOCATION</label>
      <input id="from" type="text" placeholder="Where should we pick you up?">

      <label for="to">DESTINATION</label>
      <input id="to" type="text" placeholder="Where are you going?">

      <button onclick="bookRide()">Book a Ride</button>
      <div id="message"></div>
    </section>

    <p class="note">Simple. Transparent. Convenient.</p>
  </main>

  <script>
    function bookRide() {
      const from = document.getElementById('from').value.trim();
      const to = document.getElementById('to').value.trim();
      const message = document.getElementById('message');

      if (!from || !to) {
        message.textContent = 'Please enter both locations.';
        return;
      }

      message.textContent =
        'Your request is ready: ' + from + ' → ' + to +
        '. Online booking will be connected in the next step.';
    }
  </script>
</body>
</html>
