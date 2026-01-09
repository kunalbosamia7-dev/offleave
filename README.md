<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>offleave — mentally on leave</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: Arial, Helvetica, sans-serif;
      background: #0f0f0f;
      color: #f5f5f5;
      line-height: 1.4;
    }
    .container {
      max-width: 1100px;
      margin: auto;
      padding: 40px 20px;
    }
    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 80px;
    }
    .logo {
      font-size: 20px;
      letter-spacing: 2px;
      text-transform: lowercase;
    }
    .hero {
      text-align: center;
      margin-bottom: 120px;
    }
    .hero h1 {
      font-size: 48px;
      font-weight: 600;
      margin-bottom: 20px;
    }
    .hero p {
      font-size: 18px;
      opacity: 0.8;
      margin-bottom: 40px;
    }
    .btn {
      display: inline-block;
      padding: 14px 32px;
      border: 1px solid #f5f5f5;
      text-decoration: none;
      color: #f5f5f5;
      transition: 0.3s;
    }
    .btn:hover {
      background: #f5f5f5;
      color: #0f0f0f;
    }
    .section {
      margin-bottom: 120px;
    }
    .section h2 {
      font-size: 32px;
      margin-bottom: 20px;
    }
    .section p {
      max-width: 600px;
      opacity: 0.8;
    }
    .product {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 40px;
      align-items: center;
    }
    .product-box {
      background: #1a1a1a;
      height: 420px;
      display: flex;
      align-items: center;
      justify-content: center;
      opacity: 0.6;
    }
    footer {
      text-align: center;
      opacity: 0.5;
      padding-bottom: 40px;
    }
    @media(max-width: 768px) {
      .hero h1 { font-size: 36px; }
      .product { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">offleave</div>
      <div>drop 001</div>
    </header>

    <section class="hero">
      <h1>mentally on leave</h1>
      <p>physically present. mentally off.<br>return date: unknown.</p>
      <a href="#product" class="btn">enter</a>
    </section>

    <section class="section" id="about">
      <h2>about offleave</h2>
      <p>
        offleave is a streetwear label for people who are tired — but still showing up.
        we make limited pieces inspired by burnout, silence, and being offline.
      </p>
    </section>

    <section class="section" id="product">
      <h2>drop 001 — burnout</h2>
      <div class="product">
        <div class="product-box">product image</div>
        <div>
          <p>
            oversized heavyweight tee with chunky back print.<br><br>
            • 240–260 gsm cotton<br>
            • oversized fit<br>
            • limited quantity, no restock
          </p>
          <br><br>
          <p>₹1299</p>
          <br>
          <a href="#" class="btn">pre-order soon</a>
        </div>
      </div>
    </section>

    <footer>
      <p>© offleave — offline for now</p>
    </footer>
  </div>
</body>
</html>
