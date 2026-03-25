[index.html](https://github.com/user-attachments/files/26228701/index.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Aniversário do Jc 🎉</title>

  <style>
    body {
      margin: 0;
      font-family: 'Segoe UI', Arial, sans-serif;
      color: white;
      text-align: center;
      overflow: hidden;

      background: linear-gradient(270deg, #ff5f6d, #ffc371, #ff5f6d);
      background-size: 600% 600%;
      animation: gradientMove 10s ease infinite;
    }

    @keyframes gradientMove {
      0% {background-position: 0% 50%;}
      50% {background-position: 100% 50%;}
      100% {background-position: 0% 50%;}
    }

    .container {
      padding: 60px 20px;
      animation: fadeIn 1.5s ease;
    }

    h1 {
      font-size: 3em;
      margin-bottom: 10px;
    }

    h2 {
      font-weight: normal;
      margin-bottom: 20px;
    }

    .card {
      background: rgba(255,255,255,0.15);
      padding: 35px;
      border-radius: 20px;
      display: inline-block;
      backdrop-filter: blur(12px);
      box-shadow: 0 8px 30px rgba(0,0,0,0.3);
      animation: slideUp 1.2s ease;
    }

    button {
      margin-top: 20px;
      padding: 15px 30px;
      border: none;
      border-radius: 12px;
      font-size: 16px;
      cursor: pointer;
      background: linear-gradient(45deg, #ffffff, #ffe3d3);
      color: #ff5f6d;
      transition: all 0.3s ease;
      box-shadow: 0 4px 15px rgba(0,0,0,0.2);
    }

    button:hover {
      transform: scale(1.1);
      box-shadow: 0 6px 20px rgba(0,0,0,0.4);
    }

    #msg {
      display: none;
      margin-top: 15px;
      font-size: 18px;
    }

    #contador {
      margin-top: 15px;
      font-size: 18px;
      font-weight: bold;
    }

    @keyframes fadeIn {
      from {opacity: 0;}
      to {opacity: 1;}
    }

    @keyframes slideUp {
      from {transform: translateY(40px); opacity: 0;}
      to {transform: translateY(0); opacity: 1;}
    }

    .confete {
      position: fixed;
      width: 8px;
      height: 8px;
      top: -10px;
      animation: cair linear infinite;
    }

    @keyframes cair {
      to {
        transform: translateY(110vh) rotate(360deg);
      }
    }
  </style>
</head>

<body>

  <div class="container">
    <h1>🎉 Você está convidado! 🎉</h1>
    <h2>Joab Costa <br><br> 16 Anos 🎂</h2>

    <div class="card">
      <p><strong>📅 Data:</strong> 01/05</p>
      <p><strong>📍 Local:</strong> Casa da Adaga</p>

      <p id="contador"></p>

      <button onclick="confirmar()">Confirmar presença</button>

      <div id="msg">🎉 Presença confirmada! Te espero lá 😄</div>
    </div>
  </div>

  <script>
    function confirmar() {
      document.getElementById("msg").style.display = "block";
      soltarConfete();
    }

    function soltarConfete() {
      for (let i = 0; i < 120; i++) {
        let confete = document.createElement("div");

        confete.style.position = "fixed";
        confete.style.left = "50vw";
        confete.style.top = "50vh";
        confete.style.width = "8px";
        confete.style.height = "8px";
        confete.style.background = ["#ff0","#0ff","#f0f","#fff","#ff5722"][Math.floor(Math.random()*5)];
        confete.style.transition = "transform 1s ease-out, opacity 1s";

        document.body.appendChild(confete);

        let x = (Math.random() - 0.5) * 600;
        let y = (Math.random() - 0.5) * 600;

        setTimeout(() => {
          confete.style.transform = `translate(${x}px, ${y}px)`;
        }, 10);

        setTimeout(() => {
          confete.style.opacity = "0";
        }, 800);

        setTimeout(() => {
          confete.remove();
        }, 1500);
      }
    }

    // contador regressivo
    const dataEvento = new Date("May 1, 2026 19:00:00").getTime();

    function atualizarContador() {
      const agora = new Date().getTime();
      const distancia = dataEvento - agora;

      const dias = Math.floor(distancia / (1000 * 60 * 60 * 24));
      const horas = Math.floor((distancia % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
      const minutos = Math.floor((distancia % (1000 * 60 * 60)) / (1000 * 60));
      const segundos = Math.floor((distancia % (1000 * 60)) / 1000);

      document.getElementById("contador").innerHTML =
        `⏳ Faltam: ${dias} dias, ${horas}h ${minutos}m ${segundos}s`;

      if (distancia < 0) {
        document.getElementById("contador").innerHTML = "🎉 A festa já começou!";
      }
    }

    setInterval(atualizarContador, 1000);
    atualizarContador();

    // confete caindo contínuo
    for (let i = 0; i < 40; i++) {
      let confete = document.createElement("div");
      confete.className = "confete";
      confete.style.left = Math.random() * 100 + "vw";
      confete.style.animationDuration = (Math.random() * 3 + 2) + "s";
      confete.style.background = ["#fff","#ff0","#0ff","#f0f"][Math.floor(Math.random()*4)];
      document.body.appendChild(confete);
    }
  </script>

</body>
</html>
