# Jarvis-
Personal Al Assistant for iPhone

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#050b16">
<title>J.A.R.V.I.S.</title>

<style>
* { box-sizing:border-box; }

body {
  margin:0;
  background:radial-gradient(circle at center,#102c49,#050b16 70%);
  color:#d9f3ff;
  font-family:Arial,sans-serif;
  min-height:100vh;
  padding:25px 18px;
}

header { text-align:center; margin-top:25px; }

h1 {
  font-size:35px;
  letter-spacing:8px;
  color:#8bdcff;
  text-shadow:0 0 18px #168bdc;
}

.status {
  color:#51e8b1;
  font-size:12px;
  letter-spacing:3px;
}

.core {
  width:170px;
  height:170px;
  margin:45px auto 25px;
  border:3px solid #42baff;
  border-radius:50%;
  display:flex;
  align-items:center;
  justify-content:center;
  box-shadow:0 0 25px #168bdc, inset 0 0 25px #168bdc;
  animation:pulse 3s infinite;
}

.core span {
  font-size:65px;
  color:#9be5ff;
}

@keyframes pulse {
  50% { box-shadow:0 0 45px #168bdc, inset 0 0 35px #168bdc; }
}

.panel {
  background:#102238cc;
  border:1px solid #245477;
  border-radius:17px;
  padding:18px;
  margin:18px 0;
}

#response {
  min-height:55px;
  line-height:1.5;
  color:#c8eaff;
}

input {
  width:100%;
  padding:15px;
  border-radius:12px;
  border:1px solid #3175a0;
  background:#071524;
  color:white;
  font-size:16px;
  outline:none;
}

button {
  background:#087cb5;
  color:white;
  border:0;
  border-radius:12px;
  padding:14px;
  font-weight:bold;
  cursor:pointer;
}

.controls {
  display:flex;
  gap:10px;
  margin-top:12px;
}

.controls button { flex:1; }

.apps {
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:12px;
}

.apps button {
  min-height:65px;
  background:#122d48;
  border:1px solid #245477;
  font-size:15px;
}

footer {
  text-align:center;
  margin:30px 0 10px;
  font-size:11px;
  color:#6689a6;
}
</style>
</head>

<body>

<header>
  <h1>J.A.R.V.I.S.</h1>
  <div class="status">● SISTEMA INICIALIZADO</div>
  <p>PERSONAL ARTIFICIAL INTELLIGENCE</p>
</header>

<div class="core">
  <span>◉</span>
</div>

<div class="panel">
  <strong>ESTADO DEL ASISTENTE</strong>
  <p id="response">Buenos días, señor. JARVIS está preparado para recibir instrucciones.</p>
</div>

<div class="panel">
  <strong>ORDEN PARA JARVIS</strong>
  <p></p>
  <input id="command" placeholder="Escriba o dicte una instrucción...">

  <div class="controls">
    <button onclick="listen()">🎙 HABLAR</button>
    <button onclick="sendCommand()">ENVIAR ➤</button>
  </div>
</div>

<div class="panel">
  <strong>APLICACIONES CONECTADAS</strong>
  <p style="color:#8baac1;font-size:12px">Accesos rápidos disponibles</p>

  <div class="apps">
    <button onclick="openApp('whatsapp')">WhatsApp</button>
    <button onclick="openApp('spotify')">Spotify</button>
    <button onclick="openApp('instagram')">Instagram</button>
    <button onclick="openApp('tiktok')">TikTok</button>
    <button onclick="openApp('roblox')">Roblox</button>
  </div>
</div>

<footer>
  J.A.R.V.I.S. PERSONAL SYSTEM · VERSION 1.0
</footer>

<script>
const response = document.getElementById("response");
const command = document.getElementById("command");

function speak(text) {
  if (!("speechSynthesis" in window)) {
    response.textContent = text;
    return;
  }

  speechSynthesis.cancel();

  const voice = new SpeechSynthesisUtterance(text);
  voice.lang = "es-MX";
  voice.rate = 0.88;
  voice.pitch = 0.72;

  speechSynthesis.speak(voice);
}

function answer(text) {
  response.textContent = text;
  speak(text);
}

function openApp(app) {
  const links = {
    whatsapp:"https://wa.me/",
    spotify:"https://open.spotify.com/",
    instagram:"https://www.instagram.com/",
    tiktok:"https://www.tiktok.com/",
    roblox:"https://www.roblox.com/"
  };

  if (links[app]) {
    answer("Abriendo " + app + ", señor.");
    window.open(links[app], "_blank");
  }
}

function sendCommand() {
  const text = command.value.trim().toLowerCase();

  if (!text) {
    answer("Estoy esperando una instrucción, señor.");
    return;
  }

  if (text.includes("hola") || text.includes("buenos días")) {
    answer("Buenos días, señor. Todos mis sistemas están preparados.");
  }

  else if (text.includes("hora")) {
    answer("La hora actual es " +
      new Date().toLocaleTimeString("es-MX", {
        hour:"2-digit", minute:"2-digit"
      }));
  }

  else if (text.includes("fecha") || text.includes("día")) {
    answer("Hoy es " +
      new Date().toLocaleDateString("es-MX", {
        weekday:"long", day:"numeric", month:"long"
      }));
  }

  else if (text.includes("whatsapp")) openApp("whatsapp");
  else if (text.includes("spotify") || text.includes("música")) openApp("spotify");
  else if (text.includes("instagram")) openApp("instagram");
  else if (text.includes("tiktok")) openApp("tiktok");
  else if (text.includes("roblox")) openApp("roblox");

  else {
    answer("He recibido su instrucción, señor. Esta función requiere conectar mi sistema de inteligencia artificial.");
  }

  command.value = "";
}

function listen() {
  const Recognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  if (!Recognition) {
    answer("El reconocimiento de voz no está disponible en este navegador. Puede escribir su instrucción.");
    return;
  }

  const recognition = new Recognition();
  recognition.lang = "es-MX";
  recognition.interimResults = false;

  recognition.onstart = () => {
    response.textContent = "Escuchando, señor...";
  };

  recognition.onresult = (event) => {
    command.value = event.results[0][0].transcript;
    sendCommand();
  };

  recognition.onerror = () => {
    answer("No pude reconocer la instrucción. Inténtelo nuevamente.");
  };

  recognition.start();
}
</script>

</body>
</html>
