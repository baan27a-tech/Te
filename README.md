# Te
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Galaxia para ti</title>
  <style>
    body { margin:0; height:100vh; background:#000; overflow:hidden; color:#fff; font-family:sans-serif; }
    .stars { position:absolute; width:100%; height:100%; background: radial-gradient(ellipse at bottom, #1b0033 0%, #000 100%); }
    .content { position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); text-align:center; z-index:2; }
    h1 { font-size:4rem; text-shadow:0 0 30px #ffd700; animation:glow 4s infinite alternate; }
    p { font-size:2rem; opacity:0.9; }
    @keyframes glow { from {text-shadow:0 0 10px #fff, 0 0 20px #ff0;} to {text-shadow:0 0 30px #fff, 0 0 60px #ff4500;} }
    /* Estrellas simples con CSS */
    .stars::before { content:''; position:absolute; top:0; left:0; right:0; bottom:0; background:transparent; box-shadow: 
      100px 200px #fff, 300px 400px #ffd700, 500px 100px #00ffff, 700px 600px #ff69b4, /* agrega más para más estrellas */
      200px 300px #fff, 400px 500px #fff, 600px 200px #fff, ... ; /* copia y pega para más */
      opacity:0.8; animation:twinkle 5s infinite; }
    @keyframes twinkle { 0%,100% {opacity:0.5;} 50% {opacity:1;} }
  </style>
</head>
<body>
  <div class="stars"></div>
  <div class="content">
    <h1>Galaxia para ti</h1>
    <p>Donde cada estrella brilla por ti ✨💫</p>
  </div>
</body>
</html>
