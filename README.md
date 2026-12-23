# Mg-intermedio<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MG INTERMEDIO - MESA 01</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: #090909;
      color: white;
      font-family: Arial, sans-serif;
    }
    header {
      background: #151515;
      border-bottom: 3px solid #e00020;
      padding: 22px 15px;
      text-align: center;
    }
    h1 { margin: 0; color: #e00020; }
    header p { color: #bbb; margin-bottom: 0; }
    main { max-width: 900px; margin: auto; padding: 18px; }
    .panel {
      background: #181818;
      border: 1px solid #333;
      border-radius: 12px;
      padding: 18px;
      margin-bottom: 18px;
    }
    h2 { color: #ed233b; margin-top: 0; }
    input, button, textarea {
      width: 100%;
      padding: 13px;
      margin: 6px 0;
      border-radius: 7px;
      border: 1px solid #444;
      font-size: 16px;
    }
    input, textarea { background: #090909; color: white; }
    button {
      background: #d90020;
      color: white;
      border: 0;
      font-weight: bold;
      cursor: pointer;
    }
    button:active { background: #990018; }
    .seat {
      display: inline-block;
      width: 30%;
      min-width: 90px;
      background: #252525;
      border: 1px solid #444;
      border-radius: 8px;
      padding: 12px 5px;
      margin: 3px;
      text-align: center;
    }
    .muted { color: #aaa; font-size: 13px; }
    #messages {
      height: 180px;
      overflow-y: auto;
      background: #090909;
      padding: 10px;
      border-radius: 7px;
      margin-bottom: 8px;
    }
  </style>
</head>
<body>
  <header>
    <h1>MG INTERMEDIO</h1>
    <p>MESA 01 · SALA PRIVADA</p>
  </header>

  <main>
    <section class="panel">
      <h2>Entrar a la mesa</h2>
      <input id="nickname" placeholder="Escribí tu nombre">
      <button onclick="joinRoom()">ENTRAR A LA SALA</button>
      <p id="welcome" class="muted">Esperando jugadores...</p>
    </section>

    <section class="panel">
      <h2>Jugadores · 10 lugares</h2>
      <div id="seats"></div>
    </section>

    <section class="panel">
      <h2>Mesa de juego</h2>
      <p class="muted">Las cartas repartidas por el administrador se mostrarán aquí cuando conectemos el sistema de juego.</p>
      <div id="cards">🂠 🂠 🂠 🂠 🂠</div>
    </section>

    <section class="panel">
      <h2>Chat de la mesa</h2>
      <div id="messages">Bienvenidos a MG INTERMEDIO.</div>
      <input id="message" placeholder="Escribí un mensaje">
      <button onclick="sendMessage()">ENVIAR MENSAJE</button>
    </section>

    <section class="panel">
      <h2>Audio y video</h2>
      <p class="muted">La conexión de voz y video se incorporará en la siguiente etapa.</p>
    </section>

    <p class="muted">MG INTERMEDIO · Puntos ficticios · Sin dinero real</p>
  </main>

  <script>
    let players = [];
    let currentPlayer = "";

    function renderSeats() {
      const area = document.getElementById("seats");
      area.innerHTML = "";
      for (let i = 0; i < 10; i++) {
        const seat = document.createElement("div");
        seat.className = "seat";
        seat.textContent = players[i] || "Lugar " + (i + 1);
        area.appendChild(seat);
      }
    }

    function joinRoom() {
      const name = document.getElementById("nickname").value.trim();
      if (!name) {
        alert("Escribí tu nombre para entrar.");
        return;
      }
      if (players.includes(name)) {
        alert("Ese nombre ya está en esta sesión.");
        return;
      }
      if (players.length >= 10) {
        alert("La mesa está completa.");
        return;
      }
      currentPlayer = name;
      players.push(name);
      document.getElementById("welcome").textContent =
        "Bienvenido, " + name + ".";
      renderSeats();
    }

    function sendMessage() {
      const field = document.getElementById("message");
      const message = field.value.trim();
      if (!currentPlayer) {
        alert("Primero entrá a la sala.");
        return;
      }
      if (!message) return;

      const line = document.createElement("p");
      line.textContent = currentPlayer + ": " + message;
      document.getElementById("messages").appendChild(line);
      field.value = "";
    }

    renderSeats();
  </script>
</body>
</html>