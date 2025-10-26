# mk-service-point
AMDER DER UPOR ASTHA RAKHUN ABOUN AMADER SATHE THAKUN DHONOBAD.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MUNTASIN AND KAWSAR Service Point</title>

  <!-- Google Font -->
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap" rel="stylesheet">

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Poppins", sans-serif;
    }

    body {
      background: linear-gradient(135deg, #6a0dad, #00ff88);
      color: white;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    header {
      width: 100%;
      padding: 20px 40px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: rgba(0, 0, 0, 0.2);
      position: sticky;
      top: 0;
      backdrop-filter: blur(5px);
    }

    .logo {
      font-size: 28px;
      font-weight: 700;
      color: #00ff88;
      letter-spacing: 2px;
    }

    nav a {
      text-decoration: none;
      color: white;
      margin-left: 25px;
      font-weight: 500;
      transition: 0.3s;
    }

    nav a:hover {
      color: #00ff88;
    }

    .hero {
      text-align: center;
      margin-top: 80px;
      max-width: 700px;
    }

    .hero h1 {
      font-size: 40px;
      font-weight: 700;
      color: #fff;
    }

    .hero h1 span {
      color: #00ff88;
    }

    .hero p {
      margin-top: 15px;
      font-size: 18px;
      color: #f0f0f0;
    }

    .btn {
      margin-top: 30px;
      padding: 12px 25px;
      background: #00ff88;
      color: #6a0dad;
      border: none;
      border-radius: 8px;
      font-weight: 600;
      cursor: pointer;
      transition: 0.3s;
    }

    .btn:hover {
      background: #6a0dad;
      color: #fff;
    }

    footer {
      margin-top: auto;
      padding: 20px;
      background: rgba(0, 0, 0, 0.2);
      text-align: center;
      font-size: 14px;
      color: #ddd;
      width: 100%;
    }
  </style>
</head>
<body>

  <header>
    <div class="logo">MK</div>
    <nav>
      <a href="#about">About</a>
      <a href="#services">Services</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <h1>Welcome to <span>MUNTASIN AND KAWSAR</span> Service Point</h1>
    <p>We are providing professional and creative digital solutions for personal portfolios and business branding.</p>
    <button class="btn" onclick="showMessage()">Learn More</button>
  </section>

  <footer>
    © 2025 Muntasin and Kawsar | All Rights Reserved
  </footer>

  <script>
    function showMessage() {
      alert("Thank you for visiting MUNTASIN AND KAWSAR Service Point!");
    }
  </script>

</body>
</html>
