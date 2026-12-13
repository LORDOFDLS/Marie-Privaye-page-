<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Maria Kate</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,700;1,500&family=Inter:wght@300;400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#110c0f;--fg:#f6ecef;--muted:#b3a2a9;--card:#1b1418;--accent:#e0709a;--accent2:#e8b182;--line:#32252b}
@media (prefers-color-scheme:light){:root{--bg:#fbf6f4;--fg:#241b1f;--muted:#7d6e74;--card:#fff;--accent:#b2476d;--accent2:#d89a6a;--line:#eaddd9}}
*{box-sizing:border-box}
html{scroll-behavior:smooth;scroll-padding-top:70px}
body{margin:0;background:var(--bg);color:var(--fg);font-family:Inter,system-ui,sans-serif;font-weight:300;line-height:1.7}
h1,h2,h3,.serif{font-family:"Playfair Display",Georgia,serif;font-weight:500}
.hide{display:none!important}
.grad{background:linear-gradient(120deg,var(--accent),var(--accent2));-webkit-background-clip:text;background-clip:text;color:transparent}
button{font:inherit;font-weight:600;cursor:pointer;border:0;border-radius:999px;padding:12px 26px;background:linear-gradient(120deg,var(--accent),var(--accent2));color:#fff}
button.ghost{background:transparent;color:var(--accent);border:1px solid var(--accent)}

/* PIN screen */
#gate{display:flex;flex-direction:column;align-items:center;justify-content:center;min-height:100vh;padding:24px;text-align:center;background:radial-gradient(ellipse at 50% 20%,rgba(224,112,154,.22),transparent 60%)}
#gate h1{font-size:clamp(2.4rem,9vw,4.5rem);margin:0;letter-spacing:.06em}
.sub{color:var(--muted);margin:8px 0 30px;letter-spacing:.2em;text-transform:uppercase;font-size:.8rem}
.pin{display:flex;gap:10px;flex-wrap:wrap;justify-content:center}
input.code{font:inherit;font-size:1.3rem;letter-spacing:.45em;text-align:center;width:11em;max-width:80vw;padding:13px;border:1px solid var(--line);border-radius:999px;background:var(--card);color:var(--fg)}
#err{color:#e5534b;min-height:1.4em;margin-top:14px;font-size:.9rem}

/* Navigation */
nav{position:sticky;top:0;z-index:20;display:flex;justify-content:space-between;align-items:center;gap:12px;padding:12px 22px;backdrop-filter:blur(14px);background:rgba(17,12,15,.75);border-bottom:1px solid var(--line)}
nav .logo{font-size:1.15rem;letter-spacing:.12em;text-transform:uppercase}
nav .links{display:flex;gap:18px;align-items:center;overflow-x:auto;white-space:nowrap}
nav a{color:var(--fg);text-decoration:none;font-size:.85rem;opacity:.8}
nav a:hover{opacity:1;color:var(--accent)}
nav button{padding:7px 16px;font-size:.8rem}

/* Hero */
.hero{text-align:center;padding:90px 22px 70px;background:radial-gradient(ellipse at 50% 0%,rgba(224,112,154,.2),transparent 65%)}
.eyebrow{letter-spacing:.3em;text-transform:uppercase;font-size:.75rem;color:var(--accent)}
.hero h1{font-size:clamp(2.8rem,11vw,6rem);line-height:1.05;margin:14px 0}
.lead{max-width:34rem;margin:0 auto 26px;color:var(--muted);font-size:1.1rem}
#rq{min-height:3.4em;font-style:italic;font-family:"Playfair Display",Georgia,serif;font-size:1.25rem;max-width:30rem;margin:0 auto 26px;transition:opacity .5s}

/* Sections */
section.blk{max-width:1100px;margin:0 auto;padding:60px 22px}
section.blk>h2,.ghead h2{font-size:clamp(1.8rem,5vw,2.6rem);margin:0 0 6px}
.kicker{color:var(--accent);letter-spacing:.25em;text-transform:uppercase;font-size:.72rem}
.lede{color:var(--muted);max-width:38rem;margin:0 0 28px}
.about,.quotes,.policy{display:grid;gap:20px;grid-template-columns:repeat(auto-fit,minmax(250px,1fr))}
.policy{grid-template-columns:repeat(auto-fit,minmax(300px,1fr))}
.card{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:24px}
.card h3{margin:0 0 8px;font-size:1.25rem}
.card p{margin:0;color:var(--muted)}
.policy ul{margin:8px 0 0;padding-left:1.1em;color:var(--muted)}
.policy li{margin-bottom:6px}

/* Gallery */
.ghead{display:flex;justify-content:space-between;align-items:flex-end;flex-wrap:wrap;gap:12px;margin-bottom:18px}
#grid{columns:3 240px;column-gap:16px}
.item{break-inside:avoid;margin-bottom:16px;position:relative;border-radius:18px;overflow:hidden;border:1px solid var(--line);background:var(--card);transition:transform .3s,box-shadow .3s}
.item:hover{transform:translateY(-3px);box-shadow:0 14px 34px rgba(0,0,0,.25)}
.item img{display:block;width:100%;height:auto;cursor:zoom-in}
.item .del{position:absolute;top:10px;right:10px;padding:5px 12px;font-size:.75rem;background:rgba(0,0,0,.65)}
.empty{text-align:center;color:var(--muted);padding:50px 20px;font-style:italic;border:1px dashed var(--line);border-radius:20px}

/* Quotes */
.q{padding:26px;border-radius:20px;border:1px solid var(--line);background:var(--card)}
.q:before{content:"\201C";font-family:"Playfair Display",Georgia,serif;font-size:3.6rem;line-height:.6;color:var(--accent);display:block;margin-bottom:8px}
.q p{margin:0;font-family:"Playfair Display",Georgia,serif;font-style:italic;font-size:1.15rem;line-height:1.5}

footer{text-align:center;padding:40px 22px 60px;color:var(--muted);font-size:.85rem;border-top:1px solid var(--line)}
#lb{position:fixed;inset:0;background:rgba(0,0,0,.92);display:flex;align-items:center;justify-content:center;z-index:50;cursor:zoom-out}
#lb img{max-width:94vw;max-height:90vh;border-radius:12px}
</style>
</head>
<body>

<!-- PIN SCREEN -->
<section id="gate">
  <div class="sub">Private Collection</div>
  <h1 class="grad">Maria Kate</h1>
  <p class="sub">Enter your PIN to continue</p>
  <div class="pin">
    <input id="pin" class="code" type="password" inputmode="numeric" maxlength="12" autocomplete="off" placeholder="PIN">
    <button id="go">Enter</button>
  </div>
  <div id="err"></div>
<h3>NOTE:"Get your pin from maria by creating your website profile and purchasing you a log in pin"</h3>
</section>

<!-- MAIN SITE -->
<div id="site" class="hide">
  <nav>
    <span class="logo serif grad">Maria Kate</span>
    <div class="links">
      <a href="#about">About</a><a href="#gallery">Gallery</a><a href="#quotes">Quotes</a><a href="#policy">Policy</a>
      <button class="ghost" id="lock">Lock</button>
    </div>
  </nav>

  <header class="hero">
    <div class="eyebrow">Welcome in</div>
    <h1>Bold. Bright.<br><span class="grad">Beautifully Me.</span></h1>
    <p class="lead">A private little corner for favorite moments, confident smiles and a touch of glamour.</p>
    <div id="rq"></div>
    <a href="#gallery"><button>View Private Content</button></a>
  </header>

  <section class="blk" id="about">
    <div class="kicker">The story</div>
    <h2>About</h2>
    <p class="lede">A short description of what this space is and what you will find here.</p>
    <div class="about">
      <div class="card"><h3>Who I am</h3><p>Maria Kate: confident, curious and always up for a little sparkle.</p></div>
      <div class="card"><h3>What's inside</h3><p>Portraits, style moments and favorite snapshots.</p></div>
      <div class="card"><h3>The vibe</h3><p>Classy with a wink. Warm, playful and a little mysterious.</p></div>
    </div>
  </section>

  <section class="blk" id="gallery">
    <div class="ghead">
      <div><div class="kicker">Latest</div><h2>Gallery</h2></div>
     
   


  <div class="yum-card">
    <img src="https://res.cloudinary.com/ypuyeudy/image/upload/f_auto,q_auto/IMG_4047" alt="Evening yum yum">
    <p>Yum Yum Evening</p>
  </div>

</section>

  <section class="blk" id="quotes">
    <div class="kicker">Words to wear</div>
    <h2>Flirty &amp; Fearless</h2>
    <p class="lede">A little charm, a little sass, and a lot of confidence.</p>
    <div class="quotes" id="qgrid"></div>
  </section>

  <section class="blk" id="policy">
    <div class="kicker">House rules</div>
    <h2>Policy</h2>
    <p class="lede">Simple, clear, and respectful of everyone involved.</p>
    <div class="policy">
      <div class="card"><h3>Content policy</h3><ul>
        <li>Adults only (18+).</li>
        <li>Photos are non-explicit: no nudity or sexual content.</li>
        <li>Only photos of people who have agreed to be shown are allowed.</li>
        <li>No photos of minors, ever.</li></ul></div>
      <div class="card"><h3>Privacy policy</h3><ul>
        <li>Entry is by PIN. Please don't share it with anyone you don't trust.</li>
        <li>Photos are not to be copied, reposted or redistributed without permission.</li>
        <li>No personal data is collected from visitors.</li></ul></div>
      <div class="card"><h3>Terms of use</h3><ul>
        <li>By entering you confirm that you are 18 or older.</li>
        <li>Be kind and respectful. Harassment is not welcome.</li>
        <li>Want a photo removed? Contact the owner and it comes down.</li></ul></div>
    </div>
  </section>

  <footer>&copy; Maria Kate. All rights reserved.</footer>
</div>

<div id="lb" class="hide"><img alt=""></div>

<script>
(function(){
  var PIN = "244340";
  var $ = function(id){ return document.getElementById(id); };

  // Permanent photos: put image files next to this page and list them here, e.g. ["photo1.jpg","photo2.jpg"]
  var PHOTOS = [];

  var QUOTES = [
    "Confidence is the prettiest thing you can wear.",
    "Mystery is the most attractive accessory.",
    "A little sparkle, a little sass, a whole lot of me.",
    "Be the reason the room feels warmer when you walk in.",
    "Soft heart, sharp wit, and just enough trouble.",
    "Keep them guessing and keep them smiling.",
    "Classy with a wink never goes out of style.",
    "Glow like you know a secret.",
    "Charm is a language everyone understands.",
    "She walks in like the main character, because she is."
  ];

  // PIN gate
  function show(on){
    $("gate").classList.toggle("hide", on);
    $("site").classList.toggle("hide", !on);
  }
  function tryPin(){
    if ($("pin").value === PIN){
      try { sessionStorage.setItem("mk", "1"); } catch(e){}
      $("err").textContent = ""; $("pin").value = ""; show(true);
    } else {
      $("err").textContent = "Incorrect PIN. Please try again.";
      $("pin").value = ""; $("pin").focus();
    }
  }
  $("go").onclick = tryPin;
  $("pin").addEventListener("keydown", function(e){ if (e.key === "Enter") tryPin(); });
  $("lock").onclick = function(){ try { sessionStorage.removeItem("mk"); } catch(e){} show(false); };
  try { if (sessionStorage.getItem("mk") === "1") show(true); } catch(e){}

  // Gallery
  var items = PHOTOS.map(function(src){ return { src: src, local: false }; });
  function render(){
    var g = $("grid"); g.textContent = "";
    $("empty").classList.toggle("hide", items.length > 0);
    items.forEach(function(it, i){
      var d = document.createElement("div"); d.className = "item";
      var im = document.createElement("img"); im.src = it.src; im.alt = "Photo"; im.loading = "lazy";
      im.onclick = function(){ $("lb").querySelector("img").src = it.src; $("lb").classList.remove("hide"); };
      d.appendChild(im);
      if (it.local){
        var b = document.createElement("button"); b.className = "del"; b.textContent = "Remove";
        b.onclick = function(){ items.splice(i, 1); render(); };
        d.appendChild(b);
      }
      g.appendChild(d);
    });
  }
  $("lb").onclick = function(){ this.classList.add("hide"); };
  $("upBtn").onclick = function(){ $("file").click(); };
  $("file").onchange = function(){
    Array.prototype.forEach.call(this.files, function(f){
      items.unshift({ src: URL.createObjectURL(f), local: true });
    });
    this.value = ""; render();
  };
  render();

  // Quotes
  QUOTES.forEach(function(t){
    var d = document.createElement("div"); d.className = "q";
    var p = document.createElement("p"); p.textContent = t;
    d.appendChild(p); $("qgrid").appendChild(d);
  });
  var rq = $("rq"), n = 0;
  function rotate(){
    rq.style.opacity = 0;
    setTimeout(function(){ rq.textContent = "\u201C" + QUOTES[n % QUOTES.length] + "\u201D"; rq.style.opacity = 1; n++; }, 450);
  }
  rotate(); setInterval(rotate, 5000);
})();
</script>
</body>
</html>
