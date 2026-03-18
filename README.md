<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NAWS × YNS Middleman</title>
  <style>
    /* ===== Reset & Body ===== */
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #5865F2, #2C2F33);
      color: #fff;
      text-align: center;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* ===== Header ===== */
    header {
      padding: 60px 20px;
    }
    header h1 {
      font-size: 2.8rem;
      font-weight: bold;
      margin-bottom: 15px;
    }
    header p {
      font-size: 1.2rem;
      font-style: italic;
      margin-bottom: 30px;
    }

    /* ===== Rainbow Button ===== */
    .rainbow-btn {
      position: relative;
      display: inline-block;
      padding: 15px 40px;
      font-size: 1.2rem;
      font-weight: bold;
      color: #fff;
      text-decoration: none;
      text-transform: uppercase;
      border-radius: 12px;
      background: linear-gradient(90deg, red, orange, yellow, green, blue, indigo, violet);
      background-size: 400% 400%;
      animation: rainbow 8s ease infinite;
      box-shadow: 0 5px 15px rgba(0,0,0,0.3);
      transition: transform 0.2s;
    }
    .rainbow-btn:hover {
      transform: scale(1.05);
    }
    @keyframes rainbow {
      0% {background-position:0% 50%;}
      50% {background-position:100% 50%;}
      100% {background-position:0% 50%;}
    }

    /* ===== Features ===== */
    .features {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      padding: 50px 20px;
      width: 100%;
      max-width: 1200px;
      margin: 0 auto;
    }
    .card {
      background: rgba(255,255,255,0.1);
      border-radius: 15px;
      padding: 25px 20px;
      transition: transform 0.3s, background 0.3s;
      text-align: left;
    }
    .card:hover {
      transform: translateY(-10px);
      background: rgba(255,255,255,0.2);
    }
    .card h2 {
      margin-bottom: 15px;
      font-size: 1.4rem;
      font-weight: bold;
    }
    .card p {
      font-size: 1rem;
      font-style: italic;
      margin-bottom: 8px;
    }

    /* ===== Footer ===== */
    footer {
      margin-top: auto;
      padding: 20px;
      background: rgba(0,0,0,0.3);
      font-size: 0.9rem;
    }

  </style>
</head>
<body>

<header>
  <h1>🔥 NAWS × YNS Middleman 🔥</h1>
  <p><em>Bienvenue sur Naws × Yns Middleman 🙌</em></p>
  <p><em>Un serveur dédié au trade sécurisé, aux échanges fiables et à une vraie communauté active.</em></p>
  <a href="https://discord.gg/MKRtrFRWKH" class="rainbow-btn" target="_blank">Rejoindre le serveur</a>
</header>

<section class="features">
  <div class="card">
    <h2>✨ Ce qu’on te propose :</h2>
    <p>🚀 <em>Une communauté active tous les jours</em></p>
    <p>💱 <em>Trade / middleman sécurisé</em></p>
    <p>🎁 <em>Giveaways et events réguliers</em></p>
    <p>👑 <em>Staff présent, cool et réactif</em></p>
  </div>
  <div class="card">
    <h2>💥 Tu veux :</h2>
    <p>🔒 <em>Trade, PvP et échanges en toute tranquillité</em></p>
    <p>📈 <em>Rejoindre une commu dynamique</em></p>
    <p>🤝 <em>Faire tes activités clean et sans prise de tête</em></p>
  </div>
  <div class="card">
    <h2>📩 Infos importantes :</h2>
    <p>⛔ <em>Scam = ban direct</em></p>
    <p><em>Passe en ticket si besoin, on gère ça rapidement</em></p>
  </div>
</section>

<footer>
  <p>🔗 Ping: @everyone | © 2026 NAWS × YNS Middleman</p>
</footer>

</body>
</html>
