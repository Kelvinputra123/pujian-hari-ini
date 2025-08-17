<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Trixie Cantik ✨</title>
  <meta name="description" content="Website khusus untuk memuji Trixie yang cantik, pintar, dan mempesona.">
  <meta property="og:title" content="Trixie Cantik ✨">
  <meta property="og:description" content="Kumpulan pujian manis untuk Trixie.">
  <meta property="og:type" content="website">
  <meta name="theme-color" content="#ff7ad9">
  <!-- Favicon emoji via data URI -->
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ctext y='.9em' font-size='90'%3E💖%3C/text%3E%3C/svg%3E">

  <style>
    :root{
      --bg1:#ffeff7; --bg2:#fff;
      --fg:#2a2033; --pink:#ff7ad9; --violet:#8b5cf6; --glow:#ffd1f0;
      --card:#ffffffaa; --border:#ffffff80;
      --btn:#2a2033; --btnfg:#fff;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; font-family: ui-rounded, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol";
      color:var(--fg);
      background:
        radial-gradient(1200px 600px at 20% -10%, #ffe3f5 0%, transparent 60%),
        radial-gradient(1000px 600px at 120% 0%, #f3e8ff 0%, transparent 60%),
        linear-gradient(180deg, var(--bg1), var(--bg2));
      overflow-x:hidden;
    }

    /* Floating hearts background */
    .hearts{position:fixed; inset:0; pointer-events:none; z-index:0; overflow:hidden;}
    .heart{
      position:absolute; width:14px; height:14px; transform:rotate(45deg);
      background:linear-gradient(135deg, #ff8bdc, #ff58c6);
      box-shadow:0 0 10px 2px var(--glow);
      animation:float var(--dur) linear infinite;
      opacity:.8; border-radius:2px;
    }
    .heart::before,.heart::after{
      content:""; position:absolute; width:100%; height:100%; background:inherit; border-radius:50%;
    }
    .heart::before{top:-50%}
    .heart::after{left:-50%}

    @keyframes float{
      0%{transform:translateY(110vh) rotate(45deg) scale(.6)}
      100%{transform:translateY(-10vh) rotate(45deg) scale(1)}
    }

    header{
      position:sticky; top:0; z-index:3;
      backdrop-filter:saturate(150%) blur(10px);
      background:#ffffffcc; border-bottom:1px solid var(--border);
    }
    .wrap{max-width:950px; margin:0 auto; padding:14px 18px;}
    .brand{
      display:flex; gap:10px; align-items:center; font-weight:800; letter-spacing:.3px;
    }
    .brand .logo{font-size:22px}
    .brand h1{font-size:18px; margin:0}
    .brand small{font-weight:500; opacity:.7}

    main{position:relative; z-index:2}
    .hero{
      text-align:center; padding:54px 18px 16px;
    }
    .title{
      font-size:clamp(28px, 5vw, 56px);
      margin:0 0 10px;
      line-height:1.1;
      background:linear-gradient(90deg, var(--violet), var(--pink));
      -webkit-background-clip:text; background-clip:text; color:transparent;
      text-shadow:0 2px 24px #ffb3e680;
    }
    .subtitle{font-size:clamp(16px, 2.5vw, 22px); opacity:.85; margin:0 auto 22px; max-width:720px}

    .card{
      margin:24px auto; max-width:900px;
      background:var(--card); border:1px solid var(--border);
      border-radius:16px; padding:18px;
      box-shadow:0 10px 30px #ff9ed433;
      backdrop-filter: blur(6px);
    }

    .display{
      display:grid; grid-template-columns:1fr; gap:14px; align-items:center;
    }
    .compliment{
      font-size:clamp(20px, 3.2vw, 30px);
      line-height:1.3; text-align:center; padding:20px; border-radius:12px;
      background:#fff; border:1px solid #f3e8ff;
      box-shadow:0 6px 18px #c084fc2a;
      min-height:90px;
    }

    .controls{
      display:flex; flex-wrap:wrap; gap:10px; justify-content:center; align-items:center;
      padding:6px;
    }
    button,.chip{
      border:0; border-radius:999px; padding:12px 16px; cursor:pointer;
      font-weight:700; transition:transform .05s ease, box-shadow .2s ease, background .2s ease;
    }
    .primary{
      background:linear-gradient(90deg, var(--violet), var(--pink)); color:#fff;
      box-shadow:0 8px 20px #ff7ad955;
    }
    .primary:active{transform:translateY(1px)}
    .ghost{
      background:#fff; border:1px solid #efe2ff;
    }

    .input-row{
      display:flex; gap:10px; flex-wrap:wrap; justify-content:center; margin-top:6px;
    }
    input[type="text"]{
      flex:1 1 260px; padding:12px 14px; border-radius:12px; border:1px solid #eadcff;
      outline:none; font-size:15px; background:#fff;
    }

    .grid{
      display:grid; grid-template-columns:repeat(auto-fill, minmax(220px,1fr));
      gap:10px; margin-top:14px;
    }
    .chip{
      background:#fff; border:1px solid #f5eaff;
    }

    footer{
      text-align:center; padding:30px 18px 60px; color:#6b5c7a;
    }

    .pop{animation:pop .2s ease}
    @keyframes pop{0%{transform:scale(.98)}100%{transform:scale(1)}}

    @media (min-width: 720px){
      .display{grid-template-columns:1.1fr .9fr}
      .compliment{text-align:left}
    }
  </style>
</head>
<body>
  <div class="hearts" aria-hidden="true"></div>

  <header>
    <div class="wrap brand">
      <div class="logo" aria-hidden="true">💖</div>
      <div>
        <h1>Trixie Cantik</h1>
        <small>Pusat resminya pujian untuk Trixie</small>
      </div>
    </div>
  </header>

  <main class="wrap">
    <section class="hero">
      <h2 class="title">Hai, Trixie! Kamu luar biasa ✨</h2>
      <p class="subtitle">Situs kecil ini dibuat khusus untuk merayakan semua hal indah tentang Trixie: senyumnya, kebaikannya, dan caranya membuat dunia jadi lebih manis.</p>
    </section>

    <section class="card">
      <div class="display">
        <div>
          <div id="quote" class="compliment">Trixie itu cantik bukan hanya di luar, tapi juga di hati. 🌷</div>
          <div class="controls">
            <button id="more" class="primary">💫 Muji lagi</button>
            <button id="share" class="ghost">🔗 Bagikan</button>
          </div>

          <div class="input-row">
            <input id="custom" type="text" placeholder="Tulis pujianmu untuk Trixie..." maxlength="120" />
            <button id="add" class="primary">➕ Tambah</button>
          </div>
        </div>

        <div>
          <div class="grid" id="chips" aria-live="polite" aria-label="Daftar pujian"></div>
        </div>
      </div>
    </section>

    <footer>
      Dibuat dengan 💖 untuk Trixie. <br>
      <small>Tip: tekan tombol “Muji lagi” untuk kejutan-kejutan manis.</small>
    </footer>
  </main>

  <script>
    // Base compliments in Indonesian
    const compliments = [
      "Trixie itu cantik bukan hanya di luar, tapi juga di hati. 🌷",
      "Senyum Trixie seperti matahari pagi—hangat dan menenangkan.",
      "Cara Trixie berbicara selalu bikin suasana jadi lebih cerah. ✨",
      "Trixie pintar, tulus, dan mempesona. Paket lengkap! 🎁",
      "Tatapan Trixie punya superpower: bikin hari orang lain jadi lebih baik.",
      "Langkah Trixie ringan, tapi dampaknya besar. 🌟",
      "Trixie: definisi elegan dan sederhana yang berkelas.",
      "Kalau bintang bisa turun, pasti iri sama kilau Trixie. ✨",
      "Kebaikan Trixie menular—dunia butuh lebih banyak seperti kamu.",
      "Aura Trixie = mood booster instan. ⚡"
    ];

    // Render floating hearts
    const hearts = document.querySelector('.hearts');
    const HEART_COUNT = 28;
    for (let i = 0; i < HEART_COUNT; i++){
      const h = document.createElement('div');
      h.className = 'heart';
      const left = Math.random() * 100;
      const delay = Math.random() * -10;
      const scale = 0.8 + Math.random() * 0.9;
      const dur = 8 + Math.random() * 10;
      h.style.left = left + 'vw';
      h.style.animationDelay = delay + 's';
      h.style.setProperty('--dur', dur+'s');
      h.style.transform = `translateY(${90+Math.random()*40}vh) rotate(45deg) scale(${scale})`;
      hearts.appendChild(h);
    }

    // Elements
    const quoteEl = document.getElementById('quote');
    const chipsEl = document.getElementById('chips');
    const moreBtn = document.getElementById('more');
    const shareBtn = document.getElementById('share');
    const addBtn = document.getElementById('add');
    const customInput = document.getElementById('custom');

    // Local storage key
    const KEY = 'trixie-pujian';
    const userCompliments = JSON.parse(localStorage.getItem(KEY) || '[]');

    function pickRandom(){
      const pool = compliments.concat(userCompliments);
      return pool[Math.floor(Math.random()*pool.length)];
    }

    function showRandom(){
      quoteEl.textContent = pickRandom();
      quoteEl.classList.remove('pop');
      void quoteEl.offsetWidth; // restart animation
      quoteEl.classList.add('pop');
    }

    function renderChips(){
      chipsEl.innerHTML = '';
      const pool = compliments.concat(userCompliments);
      pool.forEach((c, idx)=>{
        const chip = document.createElement('button');
        chip.className = 'chip';
        chip.type = 'button';
        chip.textContent = c;
        chip.setAttribute('aria-label', 'Pujian: ' + c);
        chip.addEventListener('click', ()=>{
          quoteEl.textContent = c;
          quoteEl.classList.add('pop');
        });
        chipsEl.appendChild(chip);
      });
    }

    function addCompliment(text){
      const t = text.trim();
      if(!t) return;
      userCompliments.push(t);
      localStorage.setItem(KEY, JSON.stringify(userCompliments));
      customInput.value = '';
      renderChips();
      quoteEl.textContent = t;
      quoteEl.classList.add('pop');
    }

    // Events
    moreBtn.addEventListener('click', showRandom);
    addBtn.addEventListener('click', ()=> addCompliment(customInput.value));
    customInput.addEventListener('keydown', (e)=>{ if(e.key==='Enter'){ addCompliment(customInput.value) }});

    shareBtn.addEventListener('click', async ()=>{
      const text = `Untuk Trixie: "${quoteEl.textContent}" 💖`;
      if (navigator.share){
        try { await navigator.share({title:'Trixie Cantik ✨', text, url: location.href}); }
        catch(e){}
      } else {
        await navigator.clipboard.writeText(text + ' ' + location.href);
        shareBtn.textContent = '✅ Tersalin!';
        setTimeout(()=> shareBtn.textContent='🔗 Bagikan', 1200);
      }
    });

    // First render
    renderChips();
    showRandom();
  </script>
</body>
</html>
