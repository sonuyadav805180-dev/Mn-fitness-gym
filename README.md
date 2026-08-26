# Mn-fitness-gym
.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>IronFit Gym</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: Arial, sans-serif;
    }

    body {
      background: #111;
      color: white;
    }

    header {
      background: #181818;
      padding: 18px 25px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .logo {
      font-size: 25px;
      font-weight: bold;
    }

    nav a {
      color: white;
      text-decoration: none;
      margin-left: 15px;
    }

    .hero {
      min-height: 80vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 30px;
      background: linear-gradient(#0009, #0009),
                  url("https://images.unsplash.com/photo-1534438327276-14e5300c3a48")
                  center/cover;
    }

    .hero h1 {
      font-size: 45px;
      margin-bottom: 15px;
    }

    .hero p {
      font-size: 18px;
      margin-bottom: 25px;
    }

    .btn {
      display: inline-block;
      padding: 13px 25px;
      background: #ff3d00;
      color: white;
      text-decoration: none;
      border-radius: 6px;
      font-weight: bold;
    }

    section {
      padding: 50px 25px;
      text-align: center;
    }

    section h2 {
      font-size: 30px;
      margin-bottom: 30px;
    }

    .cards {
      display: flex;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
    }

    .card {
      background: #1e1e1e;
      padding: 25px;
      width: 280px;
      border-radius: 10px;
    }

    .card h3 {
      margin-bottom: 12px;
      color: #ff5722;
    }

    .price {
      font-size: 25px;
      margin: 15px 0;
      font-weight: bold;
    }

    footer {
      background: #181818;
      text-align: center;
      padding: 25px;
    }

    @media (max-width: 600px) {
      header {
        flex-direction: column;
        gap: 12px;
      }

      .hero h1 {
        font-size: 34px;
      }

      nav a {
        font-size: 14px;
      }
    }
  </style>
</head>

<body>

  <header>
    <div class="logo">IRONFIT 💪</div>

    <nav>
      <a href="#home">Home</a>
      <a href="#plans">Plans</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero" id="home">
    <div>
      <h1>BUILD YOUR BEST SELF</h1>
      <p>Train Hard. Stay Strong. Never Quit.</p>
      <a class="btn" href="#plans">View Plans</a>
    </div>
  </section>

  <section id="plans">
    <h2>Membership Plans</h2>

    <div class="cards">

      <div class="card">
        <h3>1 Month</h3>
        <p class="price">₹799</p>
        <p>Gym Access<br>Basic Training<br>Locker</p>
      </div>

      <div class="card">
        <h3>3 Months</h3>
        <p class="price">₹1999</p>
        <p>Gym Access<br>Personal Guidance<br>Locker</p>
      </div>

      <div class="card">
        <h3>1 Year</h3>
        <p class="price">₹5999</p>
        <p>Full Gym Access<br>Trainer Support<br>Diet Guidance</p>
      </div>

    </div>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <p>📍 Main Market, Your City</p>
    <p>📞 +91 9876543210</p>
    <br>
    <a class="btn" href="tel:+919876543210">Call Now</a>
  </section>

  <footer>
    <p>© 2026 IronFit Gym. All Rights Reserved.</p>
  </footer>

</body>
</html>
