<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#f8dce7" />
  <title>A Little Something for You</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500&display=swap" rel="stylesheet">
  <style>
    :root { --pink:#f5c8d8; --rose:#d9789b; --deep:#9f496b; --ink:#633d50; --paper:#fffafc; }
    * { box-sizing:border-box; }
    body {
      margin:0; min-height:100vh; overflow-x:hidden; color:var(--ink);
      font-family:'DM Sans',sans-serif;
      background: radial-gradient(circle at 15% 15%,#fff8fb 0,transparent 30%),
                  radial-gradient(circle at 85% 80%,#f2b9ce 0,transparent 32%),
                  linear-gradient(135deg,#fceaf1,#f6d5e2 55%,#f9e8ef);
      display:grid; place-items:center; padding:24px;
    }
    .glow { position:fixed; width:260px; height:260px; border-radius:50%; filter:blur(65px); opacity:.35; pointer-events:none; background:#ee9fbd; }
    .glow.one { top:-100px; left:-90px; } .glow.two { right:-110px; bottom:-100px; background:#d98baa; }
    .hearts { position:fixed; inset:0; overflow:hidden; pointer-events:none; }
    .heart { position:absolute; bottom:-35px; color:#d9789b; opacity:0; animation:floatUp linear infinite; }
    @keyframes floatUp { 0%{transform:translateY(0) rotate(0);opacity:0} 15%{opacity:.35} 85%{opacity:.25} 100%{transform:translateY(-110vh) rotate(35deg);opacity:0} }
    .card { width:min(100%,560px); position:relative; z-index:1; text-align:center; padding:clamp(30px,7vw,58px) clamp(22px,6vw,52px); border:1px solid rgba(255,255,255,.8); border-radius:28px; background:rgba(255,250,252,.76); box-shadow:0 24px 70px rgba(139,69,99,.14), inset 0 1px 0 #fff; backdrop-filter:blur(12px); }
    .eyebrow { color:var(--deep); text-transform:uppercase; letter-spacing:.22em; font-size:.68rem; font-weight:700; }
    .flower { width:74px; height:74px; margin:0 auto 22px; display:grid; place-items:center; border-radius:50%; background:#fbe4ed; box-shadow:0 8px 25px rgba(183,92,129,.12); font-size:2rem; }
    h1 { font-family:'Playfair Display',serif; font-size:clamp(2.1rem,8vw,3.35rem); line-height:1.12; font-weight:600; margin:14px 0 16px; color:#88445f; }
    .intro { max-width:370px; margin:0 auto 28px; line-height:1.8; color:#896879; font-size:.98rem; }
    button { border:0; cursor:pointer; border-radius:999px; padding:15px 27px; color:white; font:600 .95rem 'DM Sans',sans-serif; letter-spacing:.01em; background:linear-gradient(110deg,#d9789b,#bd6288); box-shadow:0 10px 24px rgba(189,98,136,.27); transition:transform .2s,box-shadow .2s; }
    button:hover { transform:translateY(-2px); box-shadow:0 14px 28px rgba(189,98,136,.34); }
    button:focus-visible { outline:3px solid #9f496b; outline-offset:4px; }
    .tiny { margin-top:22px; font-size:.76rem; color:#b18b9c; }
    .hidden { display:none; }
    .letter-card { text-align:left; padding:clamp(25px,6vw,43px); }
    .letter-top { text-align:center; margin-bottom:26px; }
    .letter-top .flower { width:58px;height:58px;font-size:1.55rem;margin-bottom:15px; }
    .letter-top h2 { font:600 clamp(1.8rem,7vw,2.45rem) 'Playfair Display',serif; color:#88445f; margin:8px 0; }
    .letter { background:rgba(255,255,255,.58); border:1px solid #f4dce6; border-radius:18px; padding:clamp(20px,5vw,30px); line-height:1.9; color:#745466; font-size:.97rem; }
    .letter p { margin:0 0 16px; } .letter p:last-child { margin-bottom:0; }
    .sign { margin-top:22px; font-family:'Playfair Display',serif; font-style:italic; font-size:1.15rem; color:#a65478; }
    .back { display:block; margin:24px auto 0; background:transparent; color:#a65a7b; box-shadow:none; padding:10px 16px; font-size:.85rem; }
    .back:hover { box-shadow:none; background:#fbeaf1; }
    .fade-in { animation:appear .7s ease both; }
    @keyframes appear { from{opacity:0;transform:translateY(13px)} to{opacity:1;transform:translateY(0)} }
    @media(prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.01ms!important;animation-iteration-count:1!important;scroll-behavior:auto!important;transition:none!important}}
  </style>
</head>
<body>
  <div class="glow one"></div><div class="glow two"></div>
  <div class="hearts" id="hearts" aria-hidden="true"></div>

  <main class="card" id="welcome">
    <div class="flower" aria-hidden="true">🌷</div>
    <div class="eyebrow">A little surprise</div>
    <h1>I coded this<br>just for you.</h1>
    <p class="intro">Char kami bitaw duha na Daddy GPT nag buhat ani, pero ang letter from the heart na huh.</p>
    <button id="openLetter" type="button">Open your letter <span aria-hidden="true">♡</span></button>
    <div class="tiny">Made with care, just for you.</div>
  </main>

  <main class="card letter-card hidden" id="letter" aria-live="polite">
    <div class="letter-top">
      <div class="flower" aria-hidden="true">💗</div>
      <div class="eyebrow">My unsend message for you</div>
      <h2>Hi Love,</h2>
    </div>
    <article class="letter">
      <p>Hi Love! ❤️</p>
      <p>I wanted to make something personal for you, so I decided to put a little effort into coding this letter, kay kung e sulat man gud ko ni for sure dili mo jud ma basa.</p>
      <p>I Always think about this mga 100 times na seguro hihi, kung e ingon ba jud nako sa imoha what I trully felt for you but yeah here I am telling you that Lovely Fabe R. Obina, gusto tika.</p>
      <p>But let me explain, I spend mga 5 months seguro na e sure akoang feelings about sa imoha kay I thought na crush lang tika ma wala rani, or basig obsession lang ni kay gusto man gud tika makita pero i was wrong.</p>
      <p>Nag ka dugay nag lalim man nuon akoang na feel sa imoha, seguro na pansin napud nimo na always tika gina tan aw (sorree for that I hope wala ka unconfi) dili nako ma tuyo na always ka tan awon di ka kasi nakakasawang tignan</p>
      <p>Pero don't worry I'm not telling you this because I expect and assume na you to feel the same way. I respect your feelings toward sa akoa and I know as for now naga skwela paka, or pata we trying to reach goal pa sa karon.</p>
      <p>I just wanted to be honest about my feelings and let you know that you are someone special to me.</p>
      <div class="sign">With sincerity,<br>Eliner Rama ♡</div>
    </article>
    <button class="back" id="back" type="button">← Back to the beginning</button>
  </main>

  <script>
    const hearts = document.getElementById('hearts');
    for (let i = 0; i < 13; i++) {
      const heart = document.createElement('span');
      heart.className = 'heart'; heart.textContent = Math.random() > .5 ? '♡' : '♥';
      heart.style.left = `${Math.random() * 100}%`;
      heart.style.animationDuration = `${12 + Math.random() * 13}s`;
      heart.style.animationDelay = `${Math.random() * 12}s`;
      heart.style.fontSize = `${12 + Math.random() * 17}px`;
      hearts.appendChild(heart);
    }
    const welcome = document.getElementById('welcome');
    const letter = document.getElementById('letter');
    document.getElementById('openLetter').addEventListener('click', () => {
      welcome.classList.add('hidden');
      letter.classList.remove('hidden');
      letter.classList.remove('fade-in'); void letter.offsetWidth; letter.classList.add('fade-in');
      window.scrollTo({top:0,behavior:'smooth'});
    });
    document.getElementById('back').addEventListener('click', () => {
      letter.classList.add('hidden');
      welcome.classList.remove('hidden');
      welcome.classList.remove('fade-in'); void welcome.offsetWidth; welcome.classList.add('fade-in');
      window.scrollTo({top:0,behavior:'smooth'});
    });
  </script>
</body>
</html>
