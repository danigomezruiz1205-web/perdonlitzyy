# <!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Para Lyzzzy — Travesura (no) Realizada</title>
  <!-- Fuentes mágicas de Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700&family=Crimson+Text:ital,wght@0,400;0,600;1,400&display=swap" rel="stylesheet">
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      background: radial-gradient(circle at center, #1b1726 0%, #0b0910 100%);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Crimson Text', serif;
      color: #2c1e16;
      overflow: hidden;
      padding: 20px;
    }

    /* Partículas mágicas doradas flotando en el fondo */
    .sparkle {
      position: fixed;
      width: 4px;
      height: 4px;
      background: #f5d76e;
      border-radius: 50%;
      box-shadow: 0 0 10px 2px #f5d76e;
      animation: floatUp linear infinite;
      pointer-events: none;
      opacity: 0.7;
    }

    @keyframes floatUp {
      0% { transform: translateY(100vh) scale(0.5); opacity: 0; }
      50% { opacity: 0.9; }
      100% { transform: translateY(-10vh) scale(1.2); opacity: 0; }
    }

    /* Corazones mágicos flotando alrededor del pergamino */
    .floating-heart {
      position: fixed;
      pointer-events: none;
      user-select: none;
      z-index: 1;
      animation: floatHeart linear infinite;
      filter: drop-shadow(0 0 6px rgba(211, 166, 37, 0.45));
    }

    @keyframes floatHeart {
      0% { transform: translateY(105vh) rotate(-12deg) scale(0.7); opacity: 0; }
      20% { opacity: 0.85; }
      80% { opacity: 0.85; }
      100% { transform: translateY(-12vh) rotate(14deg) scale(1.15); opacity: 0; }
    }

    /* Corazones decorativos fijos alrededor del borde del pergamino */
    .parchment-heart {
      position: absolute;
      pointer-events: none;
      user-select: none;
      font-size: 1.25rem;
      z-index: 3;
      animation: pulseHeart 2.8s ease-in-out infinite;
      filter: drop-shadow(0 2px 5px rgba(116, 0, 1, 0.35));
    }

    @keyframes pulseHeart {
      0%, 100% { transform: scale(1) rotate(var(--rot, 0deg)); }
      50% { transform: scale(1.22) rotate(var(--rot, 0deg)); }
    }

    /* Chispas y corazones de celebración al aceptar el pinki promis */
    .celebration-spark {
      position: fixed;
      width: 7px;
      height: 7px;
      border-radius: 50%;
      pointer-events: none;
      z-index: 999;
      animation: burst 1.4s ease-out forwards;
    }

    .celebration-heart {
      position: fixed;
      pointer-events: none;
      user-select: none;
      z-index: 999;
      animation: burstHeart 1.6s ease-out forwards;
    }

    @keyframes burstHeart {
      0% { transform: translate(0, 0) scale(0.6) rotate(0deg); opacity: 1; }
      100% { transform: translate(var(--tx), var(--ty)) scale(1.3) rotate(var(--rot)); opacity: 0; }
    }

    @keyframes burst {
      0% { transform: translate(0, 0) scale(1); opacity: 1; }
      100% { transform: translate(var(--tx), var(--ty)) scale(0.2); opacity: 0; }
    }

    /* Contenedor tipo pergamino antiguo */
    .parchment {
      position: relative;
      max-width: 560px;
      width: 100%;
      background: linear-gradient(135deg, #f4e4bc 0%, #e6cfa1 50%, #d8bc88 100%);
      padding: 40px 30px;
      border-radius: 12px;
      box-shadow:
        0 0 40px rgba(0, 0, 0, 0.85),
        inset 0 0 50px rgba(101, 67, 33, 0.35),
        inset 0 0 0 6px rgba(140, 98, 57, 0.18);
      border: 2px solid #8c6239;
      text-align: center;
      z-index: 2;
      animation: fadeIn 1.2s ease-out;
    }

    /* Sello de cera decorativo en la esquina */
    .wax-seal {
      position: absolute;
      top: -18px;
      right: 22px;
      width: 48px;
      height: 48px;
      background: radial-gradient(circle at 30% 30%, #9e1b1b, #5e0808);
      border-radius: 50%;
      border: 2px solid #d3a625;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.5);
      display: flex;
      align-items: center;
      justify-content: center;
      color: #f5d76e;
      font-family: 'Cinzel Decorative', cursive;
      font-size: 1.1rem;
      transform: rotate(12deg);
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: scale(0.95); }
      to { opacity: 1; transform: scale(1); }
    }

    .crest {
      font-size: 2.2rem;
      margin-bottom: 8px;
      letter-spacing: 6px;
      color: #740001;
    }

    h1 {
      font-family: 'Cinzel Decorative', cursive;
      font-size: 1.75rem;
      color: #4a1c17;
      margin-bottom: 18px;
      text-shadow: 0 1px 1px rgba(255,255,255,0.5);
    }

    .spell-intro {
      font-style: italic;
      font-size: 1.15rem;
      color: #5c3a21;
      margin-bottom: 20px;
    }

    .message {
      font-size: 1.22rem;
      line-height: 1.65;
      margin-bottom: 28px;
      text-align: justify;
    }

    .message strong {
      color: #740001;
    }

    /* Área de botones interactivos */
    .buttons {
      display: flex;
      justify-content: center;
      gap: 18px;
      flex-wrap: wrap;
      min-height: 55px;
      position: relative;
    }

    button {
      font-family: 'Cinzel Decorative', cursive;
      font-size: 0.95rem;
      padding: 12px 22px;
      border-radius: 8px;
      cursor: pointer;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    #btn-forgive {
      background: linear-gradient(180deg, #740001 0%, #4d0000 100%);
      color: #f5d76e;
      border: 1.5px solid #d3a625;
      box-shadow: 0 4px 12px rgba(116, 0, 1, 0.4);
    }

    #btn-forgive:hover {
      transform: scale(1.06);
      box-shadow: 0 0 18px rgba(211, 166, 37, 0.7);
    }

    #btn-no {
      background: #4a4a4a;
      color: #e0e0e0;
      border: 1px solid #222;
      position: relative;
      z-index: 10;
    }

    /* Mensaje oculto que aparece al aceptar el perdón */
    #final-message {
      display: none;
      margin-top: 22px;
      padding-top: 18px;
      border-top: 1px dashed #8c6239;
      animation: fadeIn 0.8s ease;
    }

    #final-message h2 {
      font-family: 'Cinzel Decorative', cursive;
      color: #1a472a;
      font-size: 1.35rem;
      margin-bottom: 10px;
    }

    .promise-badge {
      display: inline-block;
      margin-top: 10px;
      padding: 6px 16px;
      background: linear-gradient(135deg, #740001, #4a0000);
      color: #f5d76e;
      border: 1.5px solid #d3a625;
      border-radius: 20px;
      font-family: 'Cinzel Decorative', cursive;
      font-size: 0.85rem;
      box-shadow: 0 3px 10px rgba(116, 0, 1, 0.35);
    }

    .footer-note {
      margin-top: 24px;
      font-size: 0.9rem;
      color: #6e4f32;
      font-style: italic;
    }

    /* Ajustes responsivos para pantallas pequeñas */
    @media (max-width: 480px) {
      .parchment {
        padding: 30px 20px;
      }
      h1 {
        font-size: 1.45rem;
      }
      .message {
        font-size: 1.1rem;
      }
    }
  </style>
</head>
<body>

  <!-- Pergamino principal -->
  <div class="parchment">
    <!-- Corazones mágicos rodeando el contorno del pergamino -->
    <span class="parchment-heart" style="top: -14px; left: -12px; --rot: -18deg;">💛</span>
    <span class="parchment-heart" style="top: -16px; left: 26%; --rot: 10deg; animation-delay: 0.4s;">❤️</span>
    <span class="parchment-heart" style="top: -16px; right: 28%; --rot: -10deg; animation-delay: 0.8s;">💖</span>
    <span class="parchment-heart" style="top: 24%; left: -16px; --rot: -22deg; animation-delay: 0.3s;">✨</span>
    <span class="parchment-heart" style="top: 52%; left: -18px; --rot: -15deg; animation-delay: 0.7s;">💛</span>
    <span class="parchment-heart" style="top: 78%; left: -15px; --rot: -20deg; animation-delay: 1.1s;">❤️</span>
    <span class="parchment-heart" style="top: 26%; right: -16px; --rot: 20deg; animation-delay: 0.5s;">💛</span>
    <span class="parchment-heart" style="top: 54%; right: -18px; --rot: 15deg; animation-delay: 0.9s;">❤️</span>
    <span class="parchment-heart" style="top: 80%; right: -15px; --rot: 22deg; animation-delay: 1.2s;">💖</span>
    <span class="parchment-heart" style="bottom: -15px; left: -12px; --rot: -15deg; animation-delay: 0.6s;">❤️</span>
    <span class="parchment-heart" style="bottom: -16px; left: 32%; --rot: 8deg; animation-delay: 1s;">💛</span>
    <span class="parchment-heart" style="bottom: -16px; right: 32%; --rot: -8deg; animation-delay: 0.2s;">❤️</span>
    <span class="parchment-heart" style="bottom: -15px; right: -12px; --rot: 18deg; animation-delay: 0.8s;">💛</span>

    <div class="wax-seal" title="Sello Mágico">⚡</div>
    <div class="crest">💛 ⚡ 🦉 ⚡ 💛</div>
    <h1>Para Lyzzzy</h1>
    <p class="spell-intro">“Juro solemnemente que mis intenciones son pedirte perdón...”</p>

    <div class="message">
      Oye <strong>Lizz</strong>, perdón por lo de anoche. No quiero que nos alejemos por mi culpa, perdóname de verdad, <strong>te quiero millones</strong> y prometo no volver a pensar eso.<br><br>
      Claro, si me perdonas... <strong>¡Te quiero millones!</strong> ¿Pinki promis? 🤙✨
    </div>

    <div class="buttons" id="btn-area">
      <button id="btn-forgive">✨ Sí, pinki promis ✨</button>
      <button id="btn-no">Aún no (Crucio)</button>
    </div>

    <div id="final-message">
      <h2>¡Travesura realizada! Te quiero millones Lizz 💛🪄</h2>
      <p>Promesa sellada con magia de Hogwarts, sin vuelta atrás.</p>
      <div class="promise-badge">🤙 Sello de Pinki Promis Cumplida ✨</div>
    </div>

    <div class="footer-note">Enviado por lechuza urgente • Hogwarts Express</div>
  </div>

  <script>
    // Crear chispas doradas flotantes en el fondo oscuro
    for (let i = 0; i < 28; i++) {
      const s = document.createElement('div');
      s.className = 'sparkle';
      s.style.left = Math.random() * 100 + 'vw';
      s.style.animationDuration = (4 + Math.random() * 6) + 's';
      s.style.animationDelay = Math.random() * 5 + 's';
      document.body.appendChild(s);
    }

    // Crear corazones mágicos flotando alrededor de toda la pantalla
    const heartSymbols = ['💛', '❤️', '🧡', '💖', '❣️'];
    for (let i = 0; i < 24; i++) {
      const h = document.createElement('div');
      h.className = 'floating-heart';
      h.textContent = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
      h.style.left = Math.random() * 96 + 'vw';
      h.style.fontSize = (14 + Math.random() * 14) + 'px';
      h.style.animationDuration = (6 + Math.random() * 7) + 's';
      h.style.animationDelay = Math.random() * 6 + 's';
      document.body.appendChild(h);
    }

    const btnNo = document.getElementById('btn-no');
    const btnForgive = document.getElementById('btn-forgive');
    const finalMsg = document.getElementById('final-message');
    const btnArea = document.getElementById('btn-area');

    // Frases divertidas cuando el botón esquiva como Snitch Dorada
    const dodgePhrases = [
      "¡Wingardium Leviosa!",
      "¡Muy lenta, Snitch! ⚡",
      "¡Expelliarmus al rencor!",
      "¡Accio Pinki Promis! 💛",
      "¡Travesura casi realizada!"
    ];

    // Función para mover el botón "Aún no" dentro de límites seguros
    function dodgeButton() {
      const maxX = Math.min(130, window.innerWidth * 0.25);
      const maxY = 75;
      const x = (Math.random() * 2 - 1) * maxX;
      const y = (Math.random() * 2 - 1) * maxY;
      btnNo.style.transform = `translate(${x}px, ${y}px)`;
      btnNo.textContent = dodgePhrases[Math.floor(Math.random() * dodgePhrases.length)];
    }

    btnNo.addEventListener('mouseover', dodgeButton);
    btnNo.addEventListener('touchstart', (e) => {
      e.preventDefault();
      dodgeButton();
    });

    // Generar lluvia/explosión de chispas mágicas y corazones al aceptar
    function launchMagicSparks() {
      const colors = ['#f5d76e', '#ffd700', '#ffae00', '#fff3b0', '#d3a625'];
      const celebrationHearts = ['💛', '❤️', '💖', '✨'];
      const centerX = window.innerWidth / 2;
      const centerY = window.innerHeight / 2;

      for (let i = 0; i < 65; i++) {
        const spark = document.createElement('div');
        spark.className = 'celebration-spark';
        const color = colors[Math.floor(Math.random() * colors.length)];
        spark.style.background = color;
        spark.style.boxShadow = `0 0 10px 2px ${color}`;
        spark.style.left = centerX + 'px';
        spark.style.top = centerY + 'px';

        const angle = Math.random() * Math.PI * 2;
        const distance = 80 + Math.random() * 240;
        spark.style.setProperty('--tx', Math.cos(angle) * distance + 'px');
        spark.style.setProperty('--ty', Math.sin(angle) * distance + 'px');

        document.body.appendChild(spark);
        setTimeout(() => spark.remove(), 1450);
      }

      for (let i = 0; i < 30; i++) {
        const heart = document.createElement('div');
        heart.className = 'celebration-heart';
        heart.textContent = celebrationHearts[Math.floor(Math.random() * celebrationHearts.length)];
        heart.style.fontSize = (16 + Math.random() * 14) + 'px';
        heart.style.left = centerX + 'px';
        heart.style.top = centerY + 'px';

        const angle = Math.random() * Math.PI * 2;
        const distance = 70 + Math.random() * 260;
        heart.style.setProperty('--tx', Math.cos(angle) * distance + 'px');
        heart.style.setProperty('--ty', Math.sin(angle) * distance + 'px');
        heart.style.setProperty('--rot', ((Math.random() - 0.5) * 90) + 'deg');

        document.body.appendChild(heart);
        setTimeout(() => heart.remove(), 1650);
      }
    }

    // Revelar el mensaje final cuando presione "Sí, pinki promis"
    btnForgive.addEventListener('click', () => {
      btnArea.style.display = 'none';
      finalMsg.style.display = 'block';
      launchMagicSparks();
    });
  </script>
</body>
</html>
