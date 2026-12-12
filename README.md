<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KAIJO RYOTA — Motorsport Photography</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;800&family=Space+Mono:wght@400;700&family=Noto+Serif+JP:wght@400;600&display=swap');

*{margin:0;padding:0;box-sizing:border-box}
:root{
  --bg:#0a0a0a; --bg-2:#121212; --text:#ececec; --muted:#7d7d7d;
  --accent:#e11d1d; --border:#242424;
  --mono:'Space Mono',monospace; --sans:'Inter',sans-serif; --jp:'Noto Serif JP',serif;
}
html{scroll-behavior:smooth}
body{background:var(--bg);color:var(--text);font-family:var(--sans);font-weight:300;line-height:1.6;overflow-x:hidden}

/* зерно плёнки */
body::after{content:"";position:fixed;inset:0;z-index:9998;pointer-events:none;opacity:.07;mix-blend-mode:overlay;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 200 200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E")}

/* ===== ФОНОВАЯ АНИМАЦИЯ: РАЛЛИЙНОЕ АВТО ПО ТРАССЕ ===== */
.bg-anim{position:fixed;inset:0;width:100%;height:100%;z-index:0;pointer-events:none;opacity:.10}
.bg-anim .road{fill:none;stroke:#fff;stroke-width:2;stroke-dasharray:2 14;stroke-linecap:round}
.bg-anim .streak{fill:none;stroke:var(--accent);stroke-width:3;stroke-linecap:round;stroke-dasharray:60 1400}
.bg-anim .car{fill:#fff}
.bg-anim .dust{fill:#fff;opacity:.5}

/* ===== NAV ===== */
nav{position:fixed;top:0;left:0;right:0;padding:22px 48px;display:flex;justify-content:space-between;align-items:center;
  background:rgba(10,10,10,.8);backdrop-filter:blur(12px);z-index:100;border-bottom:1px solid var(--border)}
.logo{font-family:var(--mono);font-weight:700;font-size:15px;letter-spacing:2px;display:flex;align-items:center;gap:10px}
.logo .dot{width:10px;height:10px;background:var(--accent);border-radius:50%}
nav ul{display:flex;gap:20px;list-style:none;align-items:center}
nav li{display:flex;gap:20px;align-items:center}
nav a{color:var(--muted);text-decoration:none;font-family:var(--mono);font-size:11px;letter-spacing:2px;text-transform:uppercase;transition:color .3s}
nav a:hover{color:var(--text)}
nav .sep{color:var(--border)}

/* ===== HERO ===== */
.hero{min-height:100vh;display:flex;flex-direction:column;justify-content:center;padding:120px 48px 60px;position:relative;z-index:1}
.rec{font-family:var(--mono);font-size:11px;letter-spacing:3px;color:var(--accent);display:flex;align-items:center;gap:8px;margin-bottom:8px}
.rec::before{content:"";width:8px;height:8px;background:var(--accent);border-radius:50%;animation:blink 1.4s infinite}
@keyframes blink{50%{opacity:.2}}
.hero-flex{display:flex;justify-content:space-between;align-items:flex-end;gap:40px;flex-wrap:wrap}
.hero h1{font-size:clamp(70px,16vw,240px);font-weight:800;line-height:.85;letter-spacing:-6px}
.kanji{font-family:var(--jp);font-size:clamp(28px,5vw,52px);color:var(--muted);line-height:1.1;margin-top:14px;font-weight:400}
.hero-quote{font-family:var(--mono);font-size:13px;color:var(--text);max-width:340px;border-left:3px solid var(--accent);padding-left:18px;line-height:1.7}

/* ===== SECTIONS ===== */
section{padding:100px 48px;border-top:1px solid var(--border);position:relative;z-index:1}
.label{font-family:var(--mono);font-size:11px;letter-spacing:3px;color:var(--muted);margin-bottom:36px}
.label b{color:var(--accent)}

/* ===== FILTERS ===== */
.filters{display:flex;gap:12px;margin-bottom:36px;flex-wrap:wrap}
.filter{font-family:var(--mono);font-size:11px;letter-spacing:1px;text-transform:uppercase;color:var(--muted);cursor:pointer;
  padding:8px 18px;border:1px solid var(--border);background:transparent;transition:all .3s}
.filter:hover{color:var(--text);border-color:var(--muted)}
.filter.active{color:var(--accent);border-color:var(--accent)}

/* ===== GALLERY ===== */
.gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:28px}
.photo{cursor:pointer}
.photo .img-wrap{position:relative;overflow:hidden;background:var(--bg-2);aspect-ratio:4/3}
.photo img{width:100%;height:100%;object-fit:cover;filter:grayscale(25%) contrast(1.05) brightness(.92);transition:transform .7s ease,filter .4s}
.photo:hover img{transform:scale(1.05);filter:grayscale(0%) contrast(1.1) brightness(1)}
/* уголки-скобки видоискателя */
.frame{position:absolute;inset:10px;pointer-events:none;
  background:
   linear-gradient(#fff,#fff) 0 0/16px 1px, linear-gradient(#fff,#fff) 0 0/1px 16px,
   linear-gradient(#fff,#fff) 100% 0/16px 1px, linear-gradient(#fff,#fff) 100% 0/1px 16px,
   linear-gradient(#fff,#fff) 0 100%/16px 1px, linear-gradient(#fff,#fff) 0 100%/1px 16px,
   linear-gradient(#fff,#fff) 100% 100%/16px 1px, linear-gradient(#fff,#fff) 100% 100%/1px 16px;
  background-repeat:no-repeat;opacity:.7;transition:opacity .3s}
.photo:hover .frame{opacity:1}
.photo .cap{padding-top:14px}
.photo .cap h3{font-family:var(--mono);font-size:13px;font-weight:700;letter-spacing:.5px;margin-bottom:6px}
.photo .cap .row{display:flex;justify-content:space-between;font-family:var(--mono);font-size:10px;color:var(--muted);letter-spacing:1px}
.photo.hidden{display:none}

/* ===== GEAR ===== */
.gear-list{display:grid;grid-template-columns:repeat(2,1fr);gap:2px}
.gear-item{background:var(--bg-2);padding:28px;display:flex;justify-content:space-between;align-items:center;transition:background .3s}
.gear-item:hover{background:#1a1a1a}
.gear-name{font-family:var(--mono);font-size:14px}
.gear-type{font-size:11px;color:var(--muted);letter-spacing:2px;text-transform:uppercase}

/* ===== CONTACT ===== */
.contact-grid{display:grid;grid-template-columns:1fr 1fr;gap:60px}
.contact-text{font-size:30px;font-weight:300;line-height:1.35}
.contact-text em{font-style:normal;color:var(--accent)}
.contact-links{display:flex;flex-direction:column;gap:22px;justify-content:center}
.contact-link{display:flex;justify-content:space-between;padding-bottom:20px;border-bottom:1px solid var(--border);text-decoration:none;color:var(--text);transition:color .3s}
.contact-link:hover{color:var(--accent)}
.contact-link-label{font-family:var(--mono);font-size:11px;letter-spacing:2px;color:var(--muted);text-transform:uppercase}
.contact-link-value{font-size:15px}

/* ===== LIGHTBOX ===== */
.lightbox{position:fixed;inset:0;background:rgba(8,8,8,.97);backdrop-filter:blur(10px);z-index:1000;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:40px;opacity:0;pointer-events:none;transition:opacity .3s}
.lightbox.open{opacity:1;pointer-events:all}
.lightbox-close{position:absolute;top:24px;right:40px;background:none;border:1px solid var(--border);color:var(--text);font-family:var(--mono);font-size:12px;padding:8px 16px;cursor:pointer;letter-spacing:2px}
.lightbox img{max-width:90vw;max-height:72vh;object-fit:contain;border:1px solid var(--border)}
.lightbox-caption{margin-top:18px;text-align:center;font-family:var(--mono)}
.lightbox-caption h3{font-size:14px;letter-spacing:2px;margin-bottom:4px}
.lightbox-caption p{font-size:11px;color:var(--muted)}

/* ===== FOOTER ===== */
footer{padding:40px 48px;text-align:center;border-top:1px solid var(--border);position:relative;z-index:1}
.footer-text{font-family:var(--mono);font-size:11px;color:var(--muted);letter-spacing:2px}

/* ===== REVEAL ===== */
.reveal{opacity:0;transform:translateY(30px);transition:opacity .8s ease,transform .8s ease}
.reveal.visible{opacity:1;transform:none}

@media(max-width:1024px){.gallery{grid-template-columns:repeat(2,1fr)}.contact-grid{grid-template-columns:1fr}}
@media(max-width:768px){
  nav{padding:16px 20px}nav ul{display:none}
  .hero,section{padding-left:20px;padding-right:20px}
  .gallery{grid-template-columns:1fr}.gear-list{grid-template-columns:1fr}
  .hero h1{letter-spacing:-3px}
}
</style>
</head>
<body>

<!-- ФОН: раллийное авто едет по маршруту -->
<svg class="bg-anim" viewBox="0 0 1440 900" preserveAspectRatio="xMidYMid slice">
  <path id="road" class="road" d="M -80 620 C 220 620 240 320 520 360 C 760 395 720 640 980 560 C 1180 500 1180 250 1520 360"/>
  <path class="streak" d="M -80 620 C 220 620 240 320 520 360 C 760 395 720 640 980 560 C 1180 500 1180 250 1520 360">
    <animate attributeName="stroke-dashoffset" from="1460" to="0" dur="22s" repeatCount="indefinite"/>
  </path>
  <g>
    <!-- машинка -->
    <g class="car">
      <path d="M -28 6 L -28 -1 Q -28 -5 -24 -7 L -13 -9 L -7 -15 L 9 -15 L 17 -7 L 27 -5 Q 31 -3 31 1 L 31 6 Z"/>
      <circle class="dust" cx="-16" cy="8" r="6"/>
      <circle class="dust" cx="18" cy="8" r="6"/>
      <circle cx="-16" cy="8" r="3" fill="#0a0a0a"/>
      <circle cx="18" cy="8" r="3" fill="#0a0a0a"/>
      <!-- пыль позади -->
      <circle class="dust" cx="-40" cy="4" r="5"><animate attributeName="opacity" values="0;.6;0" dur="1.2s" repeatCount="indefinite"/></circle>
      <circle class="dust" cx="-52" cy="2" r="7"><animate attributeName="opacity" values="0;.4;0" dur="1.2s" begin="0.3s" repeatCount="indefinite"/></circle>
    </g>
    <animateMotion dur="22s" repeatCount="indefinite" rotate="auto">
      <mpath href="#road"/>
    </animateMotion>
  </g>
</svg>

<nav>
  <div class="logo">KAIJO <span class="dot"></span> RYOTA</div>
  <ul>
    <li><a href="#top">About</a><span class="sep">/</span></li>
    <li><a href="#work">Work</a><span class="sep">/</span></li>
    <li><a href="#gear">Gear</a><span class="sep">/</span></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<header class="hero" id="top">
  <div class="rec">REC</div>
  <div class="hero-flex">
    <div>
      <h1>KAIJO</h1>
      <div class="kanji">海城<br>良太</div>
    </div>
    <p class="hero-quote">Former WRC driver.<br>Now I capture the speed I can no longer feel behind the wheel.</p>
  </div>
</header>

<section id="work" class="reveal">
  <div class="label"><b>02</b> / SELECTED WORK</div>
  <div class="filters">
    <button class="filter active" data-filter="all">All</button>
    <button class="filter" data-filter="wrc">WRC</button>
    <button class="filter" data-filter="f1">Formula 1</button>
    <button class="filter" data-filter="paddock">Paddock</button>
    <button class="filter" data-filter="portrait">Portraits</button>
    <button class="filter" data-filter="film">Film</button>
  </div>
  <div class="gallery">
    <div class="photo" data-category="wrc film" onclick="openLightbox(this)">
      <div class="img-wrap"><img src="https://images.unsplash.com/photo-1532906619279-a79e2e5f0f6c?auto=format&fit=crop&w=900&q=80" alt="Jyvaskyla Rally"><div class="frame"></div></div>
      <div class="cap"><h3>Jyväskylä Rally</h3><div class="row"><span>Kodak Portra 400</span><span>Finland · 2022</span></div></div>
    </div>
    <div class="photo" data-category="f1 paddock" onclick="openLightbox(this)">
      <div class="img-wrap"><img src="https://images.unsplash.com/photo-1568605117036-5fe5e7bab0b7?auto=format&fit=crop&w=900&q=80" alt="Monaco Grand Prix"><div class="frame"></div></div>
      <div class="cap"><h3>Monaco Grand Prix</h3><div class="row"><span>Fuji Velvia 50</span><span>Monaco · 2023</span></div></div>
    </div>
    <div class="photo" data-category="portrait" onclick="openLightbox(this)">
      <div class="img-wrap"><img src="https://images.unsplash.com/photo-1605106707878-d1e1e1a2e3d2?auto=format&fit=crop&w=900&q=80" alt="Driver Profile"><div class="frame"></div></div>
      <div class="cap"><h3>Driver Profile</h3><div class="row"><span>Ilford HP5</span><span>Silverstone · 2021</span></div></div>
    </div>
    <div class="photo" data-category="wrc film" onclick="openLightbox(this)">
      <div class="img-wrap"><img src="https://images.unsplash.com/photo-1611821064430-0d41765a2519?auto=format&fit=crop&w=900&q=80" alt="GR Yaris Rally1"><div class="frame"></div></div>
      <div class="cap"><h3>GR Yaris Rally1</h3><div class="row"><span>Cinestill 800T</span><span>Kenya · 2023</span></div></div>
    </div>
    <div class="photo" data-category="wrc" onclick="openLightbox(this)">
      <div class="img-wrap"><img src="https://images.unsplash.com/photo-1541348263662-e068662d82cd?auto=format&fit=crop&w=900&q=80" alt="Night Stage"><div class="frame"></div></div>
      <div class="cap"><h3>Night Stage</h3><div class="row"><span>Kodak Portra 400</span><span>Monte Carlo · 2022</span></div></div>
    </div>
    <div class="photo" data-category="paddock film" onclick="openLightbox(this)">
      <div class="img-wrap"><img src="https://images.unsplash.com/photo-1517148855364-9b42a07ddbb5?auto=format&fit=crop&w=900&q=80" alt="Le Mans 24h Pit Stop"><div class="frame"></div></div>
      <div class="cap"><h3>Le Mans 24h Pit Stop</h3><div class="row"><span>Tri-X 400</span><span>Le Mans · 2023</span></div></div>
    </div>
  </div>
</section>

<section id="gear" class="reveal">
  <div class="label"><b>03</b> / GEAR</div>
  <div class="gear-list">
    <div class="gear-item"><span class="gear-name">Leica M6</span><span class="gear-type">35mm Film</span></div>
    <div class="gear-item"><span class="gear-name">Sony A7RV</span><span class="gear-type">Digital Body</span></div>
    <div class="gear-item"><span class="gear-name">Kodak Portra 400</span><span class="gear-type">Film Stock</span></div>
    <div class="gear-item"><span class="gear-name">70-200mm f/2.8 GM</span><span class="gear-type">Lens</span></div>
  </div>
</section>

<section id="contact" class="reveal">
  <div class="label"><b>04</b> / CONTACT</div>
  <div class="contact-grid">
    <div class="contact-text">Let's create something <em>timeless</em> together. Available for commissions, editorial and trackside assignments.</div>
    <div class="contact-links">
      <a href="mailto:hello@kaijoryota.com" class="contact-link"><span class="contact-link-label">Email</span><span class="contact-link-value">hello@kaijoryota.com</span></a>
      <a href="#" class="contact-link"><span class="contact-link-label">Instagram</span><span class="contact-link-value">@kaijo.ryota</span></a>
      <a href="#" class="contact-link"><span class="contact-link-label">Location</span><span class="contact-link-value">Tokyo, Japan</span></a>
    </div>
  </div>
</section>

<footer><div class="footer-text">© 2024 KAIJO RYOTA — ALL RIGHTS RESERVED</div></footer>

<div class="lightbox" id="lightbox" onclick="closeLightbox(event)">
  <button class="lightbox-close" onclick="closeLightbox(event)">CLOSE [ESC]</button>
  <img id="lightbox-img" src="" alt="">
  <div class="lightbox-caption"><h3 id="lightbox-title"></h3><p id="lightbox-meta"></p></div>
</div>

<script>
const obs=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting)e.target.classList.add('visible')}),{threshold:.1});
document.querySelectorAll('.reveal').forEach(el=>obs.observe(el));

document.querySelectorAll('.filter').forEach(f=>f.addEventListener('click',()=>{
  document.querySelectorAll('.filter').forEach(x=>x.classList.remove('active'));
  f.classList.add('active');
  const c=f.dataset.filter;
  document.querySelectorAll('.photo').forEach(p=>{
    p.classList.toggle('hidden',!(c==='all'||p.dataset.category.split(' ').includes(c)));
  });
}));

const lb=document.getElementById('lightbox');
function openLightbox(el){
  document.getElementById('lightbox-img').src=el.querySelector('img').src;
  document.getElementById('lightbox-title').textContent=el.querySelector('h3').textContent;
  document.getElementById('lightbox-meta').textContent=el.querySelector('.row').textContent.replace(/\s+/g,' ');
  lb.classList.add('open');document.body.style.overflow='hidden';
}
function closeLightbox(e){if(e.target===lb||e.target.classList.contains('lightbox-close')){lb.classList.remove('open');document.body.style.overflow=''}}
document.addEventListener('keydown',e=>{if(e.key==='Escape'&&lb.classList.contains('open')){lb.classList.remove('open');document.body.style.overflow=''}});
</script>
</body>
</html><img width="640" height="853" alt="1000013198" src="https://github.com/user-attachments/assets/231c9d74-f681-461a-a6d3-d44b85cfb23f" />
<img width="736" height="920" alt="1000013199" src="https://github.com/user-attachments/assets/d2bd4a4f-9370-4084-b2f7-cbdc6cda46a0" />
<img width="694" height="1201" alt="1000013200" src="https://github.com/user-attachments/assets/7c97d95b-1c8b-476a-a25f-c169bf45bc1e" />
<img width="736" height="920" alt="1000013201" src="https://github.com/user-attachments/assets/8874775c-d02e-4f08-864e-8a50a939b471" />
