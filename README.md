<!doctype html>
<html lang="kk">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#0b1020">
  <meta name="description" content="Әртүрлі экранға бейімделген мультимедиялық веб-бет: видео, аудио және responsive дизайн.">
  <title>Мультимедиа әлемі — СРОП 2</title>
  <style>
    :root {
      color-scheme: dark;
      --bg: #0b1020;
      --panel: #11182b;
      --panel-soft: #151e34;
      --text: #f2f5ff;
      --muted: #a5afc6;
      --line: rgba(191, 205, 238, .13);
      --lime: #c4f36b;
      --cyan: #77d7e8;
      --violet: #aa94ff;
      --radius: 24px;
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
    }

    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      min-width: 320px;
      background:
        radial-gradient(ellipse at 78% 2%, rgba(71, 96, 173, .15), transparent 36rem),
        var(--bg);
      color: var(--text);
      line-height: 1.55;
    }
    a { color: inherit; text-decoration: none; }
    button { font: inherit; }
    .container { width: min(1160px, calc(100% - 48px)); margin-inline: auto; }
    .site-header {
      position: sticky;
      top: 0;
      z-index: 5;
      border-bottom: 1px solid var(--line);
      background: rgba(11, 16, 32, .82);
      backdrop-filter: blur(18px);
    }
    .header-row {
      min-height: 76px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
    }
    .brand { display: inline-flex; align-items: center; gap: 11px; font-weight: 750; letter-spacing: -.03em; }
    .brand-mark {
      width: 34px; height: 34px; display: grid; place-items: center;
      border-radius: 11px; color: #101625; background: var(--lime); font-size: 18px;
    }
    .brand small { display: block; color: var(--muted); font-size: 10px; font-weight: 600; letter-spacing: .13em; text-transform: uppercase; }
    .nav { display: flex; align-items: center; gap: 30px; color: #c2cbe0; font-size: 13px; }
    .nav a:hover { color: var(--lime); }
    .header-pill { border: 1px solid var(--line); border-radius: 999px; padding: 9px 14px; color: var(--muted); font-size: 12px; }

    .hero { padding: 86px 0 66px; overflow: hidden; }
    .hero-grid { display: grid; grid-template-columns: 1.02fr .98fr; align-items: center; gap: 54px; }
    .eyebrow {
      display: inline-flex; align-items: center; gap: 9px; margin-bottom: 22px;
      color: var(--lime); font-size: 11px; font-weight: 750; letter-spacing: .16em; text-transform: uppercase;
    }
    .eyebrow::before { content: ""; width: 22px; height: 1px; background: currentColor; }
    h1 { max-width: 640px; margin: 0; font-size: clamp(42px, 5.3vw, 72px); line-height: .99; letter-spacing: -.065em; }
    h1 span { color: var(--lime); }
    .hero-copy { max-width: 500px; margin: 25px 0 0; color: var(--muted); font-size: 16px; }
    .hero-actions { display: flex; align-items: center; flex-wrap: wrap; gap: 12px; margin-top: 30px; }
    .button {
      min-height: 46px; display: inline-flex; align-items: center; justify-content: center; gap: 10px;
      padding: 0 18px; border: 1px solid transparent; border-radius: 999px; cursor: pointer;
      transition: transform .2s ease, background .2s ease, border-color .2s ease;
    }
    .button:hover { transform: translateY(-2px); }
    .button-primary { background: var(--lime); color: #111827; font-weight: 750; }
    .button-quiet { border-color: var(--line); color: var(--text); background: rgba(255,255,255,.025); }
    .button-quiet:hover { border-color: rgba(196, 243, 107, .45); }
    .hero-note { margin-top: 25px; color: #77839e; font-size: 12px; }

    .hero-art {
      position: relative; min-height: 390px; padding: 20px;
      border: 1px solid rgba(188, 205, 238, .16); border-radius: 31px;
      background: linear-gradient(145deg, rgba(23, 34, 58, .94), rgba(13, 19, 36, .86));
      box-shadow: 0 26px 80px rgba(0, 0, 0, .28);
    }
    .art-label { display: flex; align-items: center; justify-content: space-between; color: #b8c2d9; font-size: 11px; }
    .live-dot { display: inline-flex; align-items: center; gap: 7px; }
    .live-dot::before { content: ""; width: 7px; height: 7px; border-radius: 50%; background: var(--lime); box-shadow: 0 0 12px var(--lime); }
    .art-stage {
      position: absolute; inset: 62px 20px 20px; overflow: hidden; border-radius: 20px;
      background:
        radial-gradient(circle at 50% 38%, rgba(119, 215, 232, .25), transparent 27%),
        linear-gradient(155deg, #202e4c, #13192c 68%);
    }
    .art-stage::before, .art-stage::after {
      content: ""; position: absolute; border: 1px solid rgba(196, 243, 107, .22); border-radius: 50%;
      width: 270px; height: 270px; left: 50%; top: 43%; transform: translate(-50%, -50%);
    }
    .art-stage::after { width: 350px; height: 350px; border-color: rgba(170, 148, 255, .16); }
    .orbit {
      position: absolute; left: 50%; top: 43%; width: 195px; height: 195px; transform: translate(-50%, -50%);
      border: 1px solid rgba(255,255,255,.25); border-radius: 50%; animation: orbit 16s linear infinite;
    }
    .orbit::before { content: ""; position: absolute; width: 11px; height: 11px; left: 28px; top: 24px; border-radius: 50%; background: var(--lime); box-shadow: 0 0 20px var(--lime); }
    .orb-core {
      position: absolute; width: 118px; height: 118px; left: 50%; top: 43%; transform: translate(-50%, -50%);
      display: grid; place-items: center; border: 1px solid rgba(255,255,255,.4); border-radius: 34px;
      background: linear-gradient(145deg, rgba(196,243,107,.9), rgba(119,215,232,.75));
      box-shadow: 0 0 80px rgba(119,215,232,.3); color: #111827; font-size: 46px;
      animation: float 4s ease-in-out infinite;
    }
    .sound-bars { position: absolute; left: 50%; bottom: 24px; transform: translateX(-50%); display: flex; align-items: center; gap: 5px; height: 38px; }
    .sound-bars i { display: block; width: 4px; height: 15px; border-radius: 6px; background: var(--lime); animation: sound 1s ease-in-out infinite alternate; }
    .sound-bars i:nth-child(3n) { animation-delay: -.5s; height: 29px; background: var(--cyan); }
    .sound-bars i:nth-child(2n) { animation-delay: -.25s; height: 21px; }
    @keyframes orbit { to { transform: translate(-50%, -50%) rotate(360deg); } }
    @keyframes float { 50% { transform: translate(-50%, calc(-50% - 9px)) rotate(4deg); } }
    @keyframes sound { to { transform: scaleY(.45); opacity: .65; } }

    .section { padding: 70px 0; }
    .section-heading { display: flex; align-items: end; justify-content: space-between; gap: 30px; margin-bottom: 28px; }
    .section-kicker { margin: 0 0 10px; color: var(--cyan); font-size: 11px; font-weight: 750; letter-spacing: .16em; text-transform: uppercase; }
    h2 { margin: 0; font-size: clamp(29px, 3.2vw, 42px); line-height: 1.08; letter-spacing: -.045em; }
    .section-intro { max-width: 410px; margin: 0; color: var(--muted); font-size: 14px; }
    .media-grid { display: grid; grid-template-columns: 1.35fr .65fr; gap: 18px; }
    .media-card, .audio-card, .info-card {
      border: 1px solid var(--line); border-radius: var(--radius); background: linear-gradient(145deg, rgba(20,29,50,.96), rgba(15,22,39,.96));
    }
    .media-card { padding: 14px; }
    .player-frame { position: relative; overflow: hidden; aspect-ratio: 16 / 9; border-radius: 16px; background: #121a2c; }
    #scene { display: block; width: 100%; height: 100%; }
    .player-overlay {
      position: absolute; inset: 0; display: grid; place-items: center;
      pointer-events: none; background: linear-gradient(0deg, rgba(6,10,19,.54), transparent 48%);
    }
    .play-icon {
      width: 56px; height: 56px; display: grid; place-items: center; border: 1px solid rgba(255,255,255,.44);
      border-radius: 50%; background: rgba(9,16,32,.46); color: white; font-size: 18px; backdrop-filter: blur(10px);
    }
    .player-controls { display: flex; align-items: center; gap: 12px; padding: 13px 4px 1px; }
    .small-play { width: 35px; height: 35px; border: 0; border-radius: 50%; background: var(--lime); color: #111827; cursor: pointer; }
    .timeline { height: 4px; flex: 1; overflow: hidden; border-radius: 9px; background: #303a51; }
    .timeline-fill { width: 38%; height: 100%; border-radius: inherit; background: var(--lime); transition: width .3s ease; }
    .time, .quality { color: #929db5; font-size: 11px; white-space: nowrap; }
    .media-caption { display: flex; align-items: center; justify-content: space-between; gap: 16px; padding: 13px 4px 1px; color: var(--muted); font-size: 12px; }
    .media-caption strong { color: var(--text); font-weight: 650; }
    .audio-card { display: flex; flex-direction: column; justify-content: space-between; padding: 23px; }
    .audio-top { display: flex; justify-content: space-between; align-items: start; gap: 12px; }
    .audio-icon { width: 43px; height: 43px; display: grid; place-items: center; border-radius: 14px; color: var(--lime); background: rgba(196,243,107,.1); font-size: 20px; }
    .audio-tag { padding: 6px 9px; border: 1px solid var(--line); border-radius: 999px; color: #9ca9c1; font-size: 10px; }
    .audio-card h3 { margin: 26px 0 7px; font-size: 21px; letter-spacing: -.03em; }
    .audio-card p { margin: 0; color: var(--muted); font-size: 13px; }
    .audio-wave { display: flex; align-items: center; justify-content: center; gap: 5px; height: 76px; margin: 8px 0; }
    .audio-wave i { width: 4px; height: var(--h); border-radius: 8px; background: linear-gradient(var(--cyan), var(--violet)); opacity: .78; }
    .audio-wave.playing i { animation: sound .6s ease-in-out infinite alternate; }
    .audio-wave.playing i:nth-child(2n) { animation-delay: -.3s; }
    .audio-button { width: 100%; }

    .device-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
    .info-card { position: relative; min-height: 210px; padding: 23px; overflow: hidden; }
    .info-card::after { content: ""; position: absolute; right: -40px; bottom: -60px; width: 150px; height: 150px; border: 1px solid rgba(196,243,107,.16); border-radius: 50%; box-shadow: 0 0 0 18px rgba(196,243,107,.025), 0 0 0 38px rgba(196,243,107,.02); }
    .device-number { color: var(--lime); font-size: 11px; font-weight: 750; letter-spacing: .12em; }
    .device-icon { display: block; margin: 18px 0 13px; font-size: 23px; }
    .info-card h3 { margin: 0 0 8px; font-size: 18px; letter-spacing: -.025em; }
    .info-card p { max-width: 290px; margin: 0; color: var(--muted); font-size: 13px; }
    .spec { position: absolute; right: 20px; top: 21px; color: #8290aa; font-size: 10px; }

    .principle {
      display: grid; grid-template-columns: .75fr 1.25fr; gap: 40px; align-items: center;
      padding: 31px; border: 1px solid var(--line); border-radius: 26px;
      background: linear-gradient(110deg, rgba(196,243,107,.08), rgba(119,215,232,.035) 48%, rgba(170,148,255,.08));
    }
    .principle-mark { color: var(--lime); font-size: 70px; font-weight: 800; line-height: 1; letter-spacing: -.1em; }
    .principle p { max-width: 650px; margin: 0; color: #c6cee0; font-size: 16px; }
    .principle strong { color: var(--text); }
    .site-footer { padding: 27px 0 34px; border-top: 1px solid var(--line); color: #7f8aa3; font-size: 11px; }
    .footer-row { display: flex; justify-content: space-between; align-items: center; gap: 16px; }
    .footer-row strong { color: #cbd3e4; font-weight: 600; }

    @media (max-width: 900px) {
      .hero { padding-top: 64px; }
      .hero-grid { gap: 30px; grid-template-columns: 1fr 1fr; }
      .hero-art { min-height: 350px; }
      .nav { gap: 17px; }
      .media-grid { grid-template-columns: 1fr; }
      .audio-card { min-height: 280px; }
      .audio-card h3 { margin-top: 14px; }
      .audio-wave { height: 48px; }
    }
    @media (max-width: 650px) {
      .container { width: min(100% - 32px, 520px); }
      .header-row { min-height: 66px; gap: 12px; }
      .nav { gap: 14px; overflow-x: auto; white-space: nowrap; font-size: 12px; scrollbar-width: none; }
      .nav::-webkit-scrollbar { display: none; }
      .header-pill { display: none; }
      .hero { padding: 53px 0 42px; }
      .hero-grid { grid-template-columns: 1fr; gap: 32px; }
      h1 { font-size: clamp(43px, 12vw, 62px); }
      .hero-copy { font-size: 14px; }
      .hero-art { min-height: 310px; padding: 16px; border-radius: 25px; }
      .art-stage { inset: 54px 16px 16px; }
      .section { padding: 49px 0; }
      .section-heading { align-items: start; flex-direction: column; gap: 13px; margin-bottom: 20px; }
      .section-intro { font-size: 13px; }
      .device-grid { grid-template-columns: 1fr; gap: 12px; }
      .info-card { min-height: 177px; padding: 19px; }
      .device-icon { margin: 12px 0 8px; }
      .principle { grid-template-columns: 1fr; gap: 16px; padding: 22px; }
      .principle-mark { font-size: 53px; }
      .principle p { font-size: 14px; }
      .media-card { padding: 9px; }
      .media-caption { align-items: start; flex-direction: column; gap: 4px; }
      .audio-card { padding: 19px; }
      .footer-row { align-items: start; flex-direction: column; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
    }
  </style>
</head>
<body>
  <header class="site-header">
    <div class="container header-row">
      <a class="brand" href="#top" aria-label="Мультимедиа әлемі, басты бет">
        <span class="brand-mark" aria-hidden="true">M</span>
        <span>Мультимедиа әлемі<small>СРОП 2 · мультимедиялық технологиялар</small></span>
      </a>
      <nav class="nav" aria-label="Негізгі навигация">
        <a href="#media">Медиа</a>
        <a href="#devices">Экрандар</a>
        <a href="#about">Жоба туралы</a>
      </nav>
      <span class="header-pill">Responsive design</span>
    </div>
  </header>

  <main id="top">
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <div class="eyebrow">СРОП 2 · Практикалық жұмыс</div>
          <h1>Бір контент.<br><span>Әр экранға</span><br>ыңғайлы.</h1>
          <p class="hero-copy">Мультимедиялық веб-бет экран өлшеміне қарай икемделеді: телефонда — ықшам, планшетте — теңгерімді, компьютерде — кең әрі мазмұнды.</p>
          <div class="hero-actions">
            <a class="button button-primary" href="#media">Медианы көру <span aria-hidden="true">↘</span></a>
            <a class="button button-quiet" href="#devices">Бейімделуді зерттеу</a>
          </div>
          <p class="hero-note">HTML · CSS media queries · JavaScript · Canvas</p>
        </div>
        <div class="hero-art" aria-label="Мультимедианы бейнелейтін анимациялық иллюстрация">
          <div class="art-label"><span>DIGITAL EXPERIENCE</span><span class="live-dot">ONLINE</span></div>
          <div class="art-stage">
            <div class="orbit"></div>
            <div class="orb-core" aria-hidden="true">✦</div>
            <div class="sound-bars" aria-hidden="true">
              <i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i><i></i>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="media">
      <div class="container">
        <div class="section-heading">
          <div><p class="section-kicker">Интерактивті медиа</p><h2>Көр. Тыңда. Байқап көр.</h2></div>
          <p class="section-intro">Беттегі анимация мен дыбыс браузерде жасалады. Ойнату батырмаларын басып, мультимедианы байқап көріңіз.</p>
        </div>
        <div class="media-grid">
          <article class="media-card">
            <div class="player-frame">
              <canvas id="scene" width="960" height="540" aria-label="Қозғалмалы жарық толқындарының анимациясы"></canvas>
              <div class="player-overlay" id="overlay" aria-hidden="true"><span class="play-icon">▶</span></div>
            </div>
            <div class="player-controls">
              <button class="small-play" id="videoToggle" type="button" aria-label="Анимацияны ойнату">▶</button>
              <div class="timeline" aria-hidden="true"><div class="timeline-fill" id="progress"></div></div>
              <span class="time" id="videoTime">00:00</span><span class="quality">HD</span>
            </div>
            <div class="media-caption"><strong>Canvas анимациясы</strong><span>Экранға сай масштабталады · 16:9</span></div>
          </article>
          <article class="audio-card">
            <div>
              <div class="audio-top"><span class="audio-icon" aria-hidden="true">♫</span><span class="audio-tag">WEB AUDIO</span></div>
              <h3>Дыбыстық тәжірибе</h3>
              <p>Қысқа әуен браузерде синтезделеді. Дыбысты қосу үшін батырманы басыңыз.</p>
            </div>
            <div class="audio-wave" id="audioWave" aria-hidden="true">
              <i style="--h:17px"></i><i style="--h:29px"></i><i style="--h:43px"></i><i style="--h:24px"></i><i style="--h:36px"></i><i style="--h:53px"></i><i style="--h:31px"></i><i style="--h:45px"></i><i style="--h:22px"></i><i style="--h:37px"></i><i style="--h:49px"></i><i style="--h:26px"></i><i style="--h:41px"></i><i style="--h:19px"></i><i style="--h:33px"></i>
            </div>
            <button class="button button-quiet audio-button" id="audioToggle" type="button" aria-pressed="false"><span aria-hidden="true">▶</span><span>Дыбысты қосу</span></button>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="devices">
      <div class="container">
        <div class="section-heading">
          <div><p class="section-kicker">Responsive design</p><h2>Үш экран. Бір тәжірибе.</h2></div>
          <p class="section-intro">Икемді тор, салыстырмалы өлшемдер және media query контентті әр құрылғыға бейімдейді.</p>
        </div>
        <div class="device-grid">
          <article class="info-card">
            <span class="device-number">01 / MOBILE</span><span class="spec">≤ 650 px</span>
            <span class="device-icon" aria-hidden="true">▯</span>
            <h3>Смартфон</h3>
            <p>Бір бағанды құрылым, ірі батырмалар және тік айналдыру. Мазмұн саусақпен басқаруға ыңғайлы.</p>
          </article>
          <article class="info-card">
            <span class="device-number">02 / TABLET</span><span class="spec">651–900 px</span>
            <span class="device-icon" aria-hidden="true">▭</span>
            <h3>Планшет</h3>
            <p>Блоктар кеңістікке қарай қайта орналасады. Мәтін мен медиа арасындағы тепе-теңдік сақталады.</p>
          </article>
          <article class="info-card">
            <span class="device-number">03 / DESKTOP</span><span class="spec">&gt; 900 px</span>
            <span class="device-icon" aria-hidden="true">▱</span>
            <h3>Компьютер</h3>
            <p>Кең экранда екі бағанды композиция, қосымша бос кеңістік және толық навигация көрінеді.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section" id="about">
      <div class="container">
        <div class="principle">
          <div class="principle-mark">01—03</div>
          <p><strong>Жобаның мақсаты:</strong> мультимедиялық элементтері бар веб-бетті әртүрлі экран өлшеміне бейімдеу. Негізгі тәсілдер: икемді CSS торы, үш breakpoint, масштабталатын Canvas және JavaScript арқылы басқарылатын аудио.</p>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer">
    <div class="container footer-row"><strong>Мультимедиа әлемі · СРОП 2</strong><span>Мультимедиялық технологиялар пәні</span></div>
  </footer>

  <script>
    const canvas = document.getElementById("scene");
    const ctx = canvas.getContext("2d");
    const toggle = document.getElementById("videoToggle");
    const overlay = document.getElementById("overlay");
    const progress = document.getElementById("progress");
    const timeLabel = document.getElementById("videoTime");
    let playing = false;
    let startedAt = 0;
    let elapsed = 0;

    function drawScene(seconds) {
      const w = canvas.width;
      const h = canvas.height;
      const background = ctx.createLinearGradient(0, 0, w, h);
      background.addColorStop(0, "#172846");
      background.addColorStop(.55, "#18203a");
      background.addColorStop(1, "#111728");
      ctx.fillStyle = background;
      ctx.fillRect(0, 0, w, h);

      const centerX = w * .52;
      const centerY = h * .46;
      for (let i = 0; i < 7; i++) {
        const radius = 65 + i * 37 + Math.sin(seconds * 1.5 + i) * 8;
        ctx.beginPath();
        ctx.arc(centerX, centerY, radius, 0, Math.PI * 2);
        ctx.strokeStyle = i % 2 ? "rgba(119,215,232,.20)" : "rgba(196,243,107,.18)";
        ctx.lineWidth = 2;
        ctx.stroke();
      }
      const glow = ctx.createRadialGradient(centerX, centerY, 4, centerX, centerY, 150);
      glow.addColorStop(0, "rgba(196,243,107,.85)");
      glow.addColorStop(.42, "rgba(119,215,232,.35)");
      glow.addColorStop(1, "rgba(119,215,232,0)");
      ctx.fillStyle = glow;
      ctx.fillRect(centerX - 160, centerY - 160, 320, 320);

      for (let i = 0; i < 42; i++) {
        const x = (i * 97 + 37) % w;
        const y = (i * 53 + 21) % h;
        const alpha = .22 + ((Math.sin(seconds * 2 + i) + 1) / 2) * .56;
        ctx.beginPath();
        ctx.arc(x, y, i % 5 === 0 ? 3 : 1.5, 0, Math.PI * 2);
        ctx.fillStyle = "rgba(242,245,255," + alpha + ")";
        ctx.fill();
      }
      ctx.save();
      ctx.translate(centerX, centerY);
      ctx.rotate(seconds * .24);
      ctx.strokeStyle = "rgba(242,245,255,.7)";
      ctx.lineWidth = 2;
      ctx.strokeRect(-48, -48, 96, 96);
      ctx.fillStyle = "rgba(196,243,107,.88)";
      ctx.fillRect(-31, -31, 62, 62);
      ctx.restore();
    }

    function render(now) {
      const seconds = playing ? (now - startedAt) / 1000 + elapsed : elapsed;
      drawScene(seconds);
      const clipSeconds = seconds % 30;
      progress.style.width = (clipSeconds / 30 * 100) + "%";
      timeLabel.textContent = "00:" + String(Math.floor(clipSeconds)).padStart(2, "0");
      if (playing) requestAnimationFrame(render);
    }
    function setPlaying(value) {
      playing = value;
      if (playing) {
        startedAt = performance.now();
        toggle.textContent = "Ⅱ";
        toggle.setAttribute("aria-label", "Анимацияны тоқтату");
        overlay.hidden = true;
        requestAnimationFrame(render);
      } else {
        elapsed += (performance.now() - startedAt) / 1000;
        toggle.textContent = "▶";
        toggle.setAttribute("aria-label", "Анимацияны ойнату");
        overlay.hidden = false;
        drawScene(elapsed);
      }
    }
    toggle.addEventListener("click", () => setPlaying(!playing));
    drawScene(0);

    let audioContext;
    let oscillators = [];
    let masterGain;
    const audioButton = document.getElementById("audioToggle");
    const audioWave = document.getElementById("audioWave");
    function startSound() {
      const AudioContextType = window.AudioContext || window.webkitAudioContext;
      if (!AudioContextType) {
        audioButton.querySelector("span:last-child").textContent = "Бұл браузер аудионы қолдамайды";
        return;
      }
      audioContext = audioContext || new AudioContextType();
      audioContext.resume();
      masterGain = audioContext.createGain();
      masterGain.gain.setValueAtTime(.0001, audioContext.currentTime);
      masterGain.gain.exponentialRampToValueAtTime(.035, audioContext.currentTime + .35);
      masterGain.connect(audioContext.destination);
      [220, 329.63, 440].forEach((frequency, index) => {
        const oscillator = audioContext.createOscillator();
        const toneGain = audioContext.createGain();
        oscillator.type = index === 1 ? "triangle" : "sine";
        oscillator.frequency.value = frequency;
        toneGain.gain.value = index === 2 ? .22 : .45;
        oscillator.connect(toneGain);
        toneGain.connect(masterGain);
        oscillator.start();
        oscillators.push(oscillator);
      });
      audioWave.classList.add("playing");
      audioButton.setAttribute("aria-pressed", "true");
      audioButton.innerHTML = "<span aria-hidden=\"true\">Ⅱ</span><span>Дыбысты тоқтату</span>";
    }
    function stopSound() {
      if (masterGain && audioContext) {
        masterGain.gain.cancelScheduledValues(audioContext.currentTime);
        masterGain.gain.setTargetAtTime(.0001, audioContext.currentTime, .08);
        const stoppingOscillators = oscillators;
        oscillators = [];
        window.setTimeout(() => {
          stoppingOscillators.forEach((oscillator) => { try { oscillator.stop(); } catch (error) {} });
        }, 350);
      }
      audioWave.classList.remove("playing");
      audioButton.setAttribute("aria-pressed", "false");
      audioButton.innerHTML = "<span aria-hidden=\"true\">▶</span><span>Дыбысты қосу</span>";
    }
    audioButton.addEventListener("click", () => {
      if (audioButton.getAttribute("aria-pressed") === "true") stopSound();
      else startSound();
    });
  </script>
</body>
</html>
