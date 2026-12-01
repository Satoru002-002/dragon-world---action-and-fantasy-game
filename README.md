<!DOCTYPE html>
<html lang="ta">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dragon World — Action & Fantasy Game</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", system-ui, -apple-system, sans-serif;
    }

    body {
      background: #050814;
      color: #eef6ff;
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Loading Screen (00:09 - 00:10 style) */
    #preloader {
      position: fixed;
      inset: 0;
      background: radial-gradient(circle at center, #0e1d42 0%, #040711 75%);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      z-index: 999;
      transition: opacity 0.6s ease, visibility 0.6s ease;
    }

    #preloader.hidden {
      opacity: 0;
      visibility: hidden;
    }

    .loader-title {
      font-size: clamp(1.8rem, 4vw, 3rem);
      font-weight: 800;
      letter-spacing: 3px;
      color: #67e8f9;
      text-shadow: 0 0 20px rgba(56, 189, 248, 0.8);
      margin-bottom: 18px;
      text-align: center;
    }

    .progress-box {
      width: min(380px, 80vw);
      height: 12px;
      background: rgba(255, 255, 255, 0.12);
      border-radius: 999px;
      overflow: hidden;
      border: 1px solid rgba(103, 232, 249, 0.4);
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, #2563eb, #22d3ee, #34d399);
      transition: width 0.2s ease;
    }

    .progress-text {
      margin-top: 10px;
      font-size: 0.95rem;
      letter-spacing: 2px;
      color: #bae6fd;
    }

    /* Main Screens */
    .screen {
      display: none;
      min-height: 100vh;
      position: relative;
      padding: 28px;
    }

    .screen.active {
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    /* Front Page / Title Screen */
    #title-screen {
      background:
        linear-gradient(to top, rgba(4, 8, 20, 0.92) 8%, rgba(6, 15, 38, 0.45) 55%, rgba(4, 8, 20, 0.78) 100%),
        /* உங்கள் பின்னணிப் படத்தை இங்கே இணைக்கவும்: url('dragon_world_bg.jpg') */
        radial-gradient(circle at 50% 30%, #1d4ed8 0%, #09132c 55%, #040712 100%);
      background-size: cover;
      background-position: center;
      align-items: center;
      text-align: center;
    }

    .top-badge {
      font-size: 0.85rem;
      letter-spacing: 3px;
      text-transform: uppercase;
      color: #7dd3fc;
      background: rgba(15, 23, 42, 0.7);
      border: 1px solid rgba(125, 211, 252, 0.35);
      padding: 6px 16px;
      border-radius: 999px;
    }

    .cast-showcase {
      display: grid;
      grid-template-columns: repeat(3, minmax(120px, 220px));
      gap: 18px;
      align-items: end;
      margin: 20px 0;
    }

    .char-card {
      background: rgba(10, 18, 40, 0.72);
      border: 1px solid rgba(96, 165, 250, 0.35);
      border-radius: 16px;
      padding: 18px 12px;
      backdrop-filter: blur(6px);
      box-shadow: 0 0 25px rgba(37, 99, 235, 0.25);
    }

    .char-card.center {
      transform: translateY(-10px);
      border-color: rgba(34, 211, 238, 0.7);
      box-shadow: 0 0 35px rgba(34, 211, 238, 0.35);
    }

    .char-card.right {
      border-color: rgba(52, 211, 153, 0.55);
      box-shadow: 0 0 25px rgba(16, 185, 129, 0.25);
    }

    .char-role {
      font-size: 0.78rem;
      color: #93c5fd;
      margin-bottom: 6px;
    }

    .char-name {
      font-weight: 700;
      font-size: 1.05rem;
    }

    .game-logo {
      font-size: clamp(2.5rem, 7vw, 5rem);
      font-weight: 900;
      letter-spacing: 4px;
      line-height: 1.05;
      background: linear-gradient(180deg, #ffffff 0%, #7dd3fc 45%, #2563eb 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 6px 24px rgba(37, 99, 235, 0.65));
    }

    .subtitle {
      margin-top: 8px;
      letter-spacing: 4px;
      font-size: 0.9rem;
      color: #bae6fd;
    }

    .menu-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      justify-content: center;
      margin-top: 22px;
    }

    button {
      cursor: pointer;
      border: none;
      border-radius: 10px;
      padding: 12px 24px;
      font-size: 1rem;
      font-weight: 700;
      transition: transform 0.15s ease, box-shadow 0.2s ease, background 0.2s ease;
    }

    button:hover {
      transform: translateY(-2px);
    }

    .btn-primary {
      background: linear-gradient(135deg, #0284c7, #2563eb);
      color: #fff;
      box-shadow: 0 6px 20px rgba(37, 99, 235, 0.5);
    }

    .btn-secondary {
      background: rgba(15, 23, 42, 0.85);
      color: #e0f2fe;
      border: 1px solid rgba(125, 211, 252, 0.45);
    }

    /* Entrance & Map Screens */
    .panel {
      max-width: 900px;
      width: 100%;
      margin: auto;
      background: rgba(10, 17, 36, 0.9);
      border: 1px solid rgba(96, 165, 250, 0.35);
      border-radius: 18px;
      padding: 28px;
      box-shadow: 0 12px 40px rgba(0, 0, 0, 0.6);
    }

    .panel h2 {
      font-size: 1.8rem;
      color: #7dd3fc;
      margin-bottom: 12px;
    }

    .panel p {
      color: #cbd5e1;
      line-height: 1.65;
      margin-bottom: 18px;
    }

    .map-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 16px;
      margin: 20px 0;
    }

    .zone-card {
      background: rgba(15, 26, 54, 0.9);
      border: 1px solid rgba(56, 189, 248, 0.35);
      border-radius: 14px;
      padding: 18px;
      text-align: left;
    }

    .zone-card h3 {
      color: #38bdf8;
      margin-bottom: 6px;
      font-size: 1.1rem;
    }

    .zone-card.locked {
      opacity: 0.6;
      border-style: dashed;
    }

    .nav-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 16px;
    }
  </style>
</head>
<body>

  <!-- Loading Overlay -->
  <div id="preloader">
    <div class="loader-title">WELCOME TO DRAGON WORLD</div>
    <div class="progress-box">
      <div class="progress-bar" id="progress-bar"></div>
    </div>
    <div class="progress-text" id="progress-text">0%</div>
  </div>

  <!-- 1. Front Page / Title Screen -->
  <section id="title-screen" class="screen active">
    <div class="top-badge">STORY • ACTION • FANTASY</div>

    <div>
      <div class="cast-showcase">
        <div class="char-card">
          <div class="char-role">BLADE VANGUARD</div>
          <div class="char-name">இடது கதாபாத்திரம்</div>
        </div>
        <div class="char-card center">
          <div class="char-role">ASTRAL ORB WIELDER</div>
          <div class="char-name">மைய கதாபாத்திரம்</div>
        </div>
        <div class="char-card right">
          <div class="char-role">EMERALD AURA</div>
          <div class="char-name">வலது கதாபாத்திரம்</div>
        </div>
      </div>

      <h1 class="game-logo">DRAGON WORLD</h1>
      <div class="subtitle">ACTION &amp; FANTASY GAME</div>

      <div class="menu-actions">
        <button class="btn-primary" onclick="showScreen('entrance-screen')">Start Game</button>
        <button class="btn-secondary" onclick="showScreen('map-screen')">World Map</button>
      </div>
    </div>

    <div style="font-size: 0.85rem; color: #94a3b8;">
      உங்கள் படங்களைச் சேர்க்க CSS-இல் உள்ள பின்னணி / கதாபாத்திரப் பகுதிகளைப் புதுப்பிக்கவும்
    </div>
  </section>

  <!-- 2. Entrance Screen -->
  <section id="entrance-screen" class="screen">
    <div class="panel">
      <h2>டிராகன் உலகின் நுழைவாயில் (Entrance)</h2>
      <p id="story-text">
        நீல நிற டிராகனின் கர்ஜனை வானத்தைக் கிழிக்கிறது. ஆற்றல் மண்டலத்தின் நுழைவாயிலில் நின்று உங்கள் முதல் பயணத்தைத் தொடங்குகிறீர்கள்.
      </p>
      <div class="nav-bar">
        <button class="btn-primary" onclick="advanceStory()">முன்னேறு (Next Scene)</button>
        <button class="btn-secondary" onclick="showScreen('map-screen')">மேப் திற (Open Map)</button>
        <button class="btn-secondary" onclick="showScreen('title-screen')">முகப்பு (Front Page)</button>
      </div>
    </div>
  </section>

  <!-- 3. Map Screen -->
  <section id="map-screen" class="screen">
    <div class="panel">
      <h2>Dragon World — வரைபடம் (Map)</h2>
      <p>கதையில் நீங்கள் செல்லக்கூடிய முக்கியப் பகுதிகளை இங்கே இணைக்கலாம்:</p>

      <div class="map-grid">
        <div class="zone-card">
          <h3>01. Entrance Gate</h3>
          <p style="margin-bottom:8px;">கதையின் தொடக்க நுழைவாயில்.</p>
          <button class="btn-primary" style="padding:8px 14px; font-size:0.9rem;" onclick="showScreen('entrance-screen')">செல்லவும்</button>
        </div>

        <div class="zone-card">
          <h3>02. Blue Orb Shrine</h3>
          <p style="margin-bottom:8px;">ஆற்றல் பயிற்சி மற்றும் முதல் உரையாடல் பகுதி.</p>
          <button class="btn-secondary" style="padding:8px 14px; font-size:0.9rem;" onclick="selectZone('Blue Orb Shrine')">பகுதியைப் பார்</button>
        </div>

        <div class="zone-card locked">
          <h3>03. Dragon Citadel</h3>
          <p style="margin-bottom:0;">அடுத்த கட்டத்தில் திறக்கப்படும் பகுதி (Locked).</p>
        </div>
      </div>

      <div class="nav-bar">
        <button class="btn-secondary" onclick="showScreen('entrance-screen')">என்ட்ரன்ஸுக்குச் செல்</button>
        <button class="btn-secondary" onclick="showScreen('title-screen')">முகப்பு (Front Page)</button>
      </div>
    </div>
  </section>

  <script>
    // 100% Loading animation
    let progress = 0;
    const bar = document.getElementById("progress-bar");
    const text = document.getElementById("progress-text");
    const preloader = document.getElementById("preloader");

    const timer = setInterval(() => {
      progress += 10;
      if (progress > 100) progress = 100;
      bar.style.width = progress + "%";
      text.textContent = progress + "%";

      if (progress === 100) {
        clearInterval(timer);
        setTimeout(() => preloader.classList.add("hidden"), 300);
      }
    }, 90);

    // Screen switcher
    function showScreen(screenId) {
      document.querySelectorAll(".screen").forEach((s) => s.classList.remove("active"));
      document.getElementById(screenId).classList.add("active");
    }

    // Entrance story steps
    const storySteps = [
      "நீல நிற டிராகனின் கர்ஜனை வானத்தைக் கிழிக்கிறது. ஆற்றல் மண்டலத்தின் நுழைவாயிலில் நின்று உங்கள் முதல் பயணத்தைத் தொடங்குகிறீர்கள்.",
      "மூன்று வீரர்களும் தங்கள் ஆற்றலை ஒருங்கிணைக்கின்றனர். அடுத்து எந்தப் பகுதிக்குச் செல்ல வேண்டும் என்பதை மேப்பில் தேர்ந்தெடுக்கலாம்."
    ];
    let stepIndex = 0;

    function advanceStory() {
      stepIndex = (stepIndex + 1) % storySteps.length;
      document.getElementById("story-text").textContent = storySteps[stepIndex];
    }

    function selectZone(zoneName) {
      document.getElementById("story-text").textContent = zoneName + " பகுதிக்குள் நுழைந்துள்ளீர்கள் — இங்கே உங்கள் கதை/போர் காட்சியைச் சேர்க்கலாம்.";
      showScreen("entrance-screen");
    }
  </script>
</body>
</html>
