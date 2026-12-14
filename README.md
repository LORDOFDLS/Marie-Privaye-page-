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
<image src="https://res.cloudinary.com/bcokgsks/image/upload/IMG_4035.jpg" alg="yummy day">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4046" alt="IMG_4046">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4051" alt="IMG_4051">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4052" alt="IMG_4052">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4007" alt="IMG_4007">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4013" alt="IMG_4013">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4033" alt="IMG_4033">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4036" alt="IMG_4036">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4034" alt="IMG_4034">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4039" alt="IMG_4039">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4048" alt="IMG_4048">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4049" alt="IMG_4049">
<img src="https://res.cloudinary.com/bcokgsks/image/upload/f_auto,q_auto/IMG_4050" alt="IMG_4050">
<video controls width="350">
    <source src="https://res.cloudinary.com/bcokgsks/video/upload/ScreenRecording_12-11-2026_19-41-27_1.mov" type="video/quicktime">
    Your browser does not support video playback.
</video>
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
<title>Marie Kate | Booking</title>

<!-- EmailJS Library -->
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>

<script>
(function() {
    emailjs.init({
        publicKey: "5q5NwQq81hwWTO7A4"
    });
})();
</script>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
}

body {
    background: linear-gradient(135deg, #fff0f5, #ffe0eb, #ffffff);
    min-height: 100vh;
    padding: 30px 15px;
    color: #222;
}

.container {
    max-width: 600px;
    margin: auto;
    background: white;
    border-radius: 22px;
    overflow: hidden;
    box-shadow: 0 10px 40px rgba(0,0,0,0.12);
}

.header {
    background: linear-gradient(135deg, #ed3d83, #a90050);
    color: white;
    text-align: center;
    padding: 40px 20px;
}

.header h1 {
    font-size: 32px;
    margin-bottom: 10px;
}

.header p {
    font-size: 15px;
}

.brand {
    display: inline-block;
    background: white;
    color: #c2185b;
    padding: 7px 18px;
    border-radius: 30px;
    font-size: 12px;
    font-weight: bold;
    margin-bottom: 18px;
}

.form-content {
    padding: 30px;
}

.section-title {
    color: #c2185b;
    font-size: 20px;
    margin-bottom: 20px;
    margin-top: 15px;
}

.form-group {
    margin-bottom: 20px;
}

label {
    display: block;
    font-weight: 600;
    margin-bottom: 9px;
    font-size: 14px;
}

input, select {
    width: 100%;
    padding: 14px;
    border: 1px solid #ddd;
    border-radius: 10px;
    outline: none;
    font-size: 14px;
    background: #fffafa;
}

input:focus, select:focus {
    border-color: #ed3d83;
    box-shadow: 0 0 5px rgba(237,61,131,0.2);
}

.price-box {
    background: #fff0f5;
    padding: 18px;
    border-radius: 12px;
    margin-bottom: 20px;
}

.price-box h3 {
    color: #c2185b;
    margin-bottom: 12px;
}

.price-box p {
    padding: 9px 0;
    border-bottom: 1px solid #f5c7d8;
    font-size: 14px;
}

.age-check {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    margin: 20px 0;
}

.age-check input {
    width: 17px;
    height: 17px;
    margin-top: 2px;
}

.age-check label {
    font-weight: normal;
    line-height: 1.5;
}

.submit-btn {
    width: 100%;
    padding: 16px;
    border: none;
    border-radius: 12px;
    background: linear-gradient(135deg, #ed3d83, #a90050);
    color: white;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    transition: 0.3s;
}

.submit-btn:hover {
    transform: translateY(-2px);
}

.submit-btn:disabled {
    opacity: 0.6;
    cursor: not-allowed;
}

.notice {
    text-align: center;
    font-size: 12px;
    color: #777;
    margin-top: 20px;
    line-height: 1.6;
}

.footer {
    background: #fff0f5;
    text-align: center;
    padding: 20px;
    color: #a90050;
    font-size: 13px;
}

.message {
    display: none;
    padding: 15px;
    border-radius: 10px;
    margin-top: 20px;
    text-align: center;
    font-size: 14px;
}

.success {
    background: #e7f8ed;
    color: #176b35;
}

.error {
    background: #ffe5e5;
    color: #a00000;
}

@media(max-width: 480px) {
    .header h1 {
        font-size: 25px;
    }

    .form-content {
        padding: 22px;
    }
}

</style>
</head>

<body>

<div class="container">

    <div class="header">

        <div class="brand">MARIE KATE</div>

        <h1>HOOK UP WITH ME ❤️</h1>

        <p>Welcome! Complete the booking enquiry form below.</p>

    </div>

    <div class="form-content">

        <h2 class="section-title">Personal Information</h2>

        <form id="bookingForm">

            <div class="form-group">
                <label>Your Full Name</label>
                <input type="text" name="name"
                placeholder="Enter your full name" required>
            </div>

            <div class="form-group">
                <label>Where Do You Live?</label>
                <input type="text" name="location"
                placeholder="Enter your city or location" required>
            </div>

            <div class="form-group">
                <label>Select Your Gender</label>
                <select name="gender" required>
                    <option value="">Choose gender</option>
                    <option>Male</option>
                    <option>Female</option>
                    <option>Other</option>
                    <option>Prefer not to say</option>
                </select>
            </div>

            <div class="form-group">
                <label>Do You Live In The UK?</label>
                <select name="uk_resident" required>
                    <option value="">Select an answer</option>
                    <option>YES</option>
                    <option>NO</option>
                </select>
            </div>

            <div class="form-group">
                <label>Your Gmail Address</label>
                <input type="email" name="email"
                placeholder="example@gmail.com" required>
            </div>

            <h2 class="section-title">Booking Preferences</h2>

            <div class="form-group">
                <label>What Do You Prefer?</label>
                <select name="service" required>
                    <option value="">Select your preference</option>
                    <option>Hook Up</option>
                    <option>Massage</option>
                </select>
            </div>

            <div class="price-box">

                <h3>Available Packages ❤️</h3>

                <p>1 Hour — £75</p>
                <p>2 Hours — £150</p>
                <p>3 Hours — £220</p>
                <p>Half A Day — £300</p>
                <p>Overnight — £350</p>

            </div>

            <div class="form-group">

                <label>Select Your Preferred Package</label>

                <select name="package" required>
                    <option value="">Choose a package</option>
                    <option value="1 Hour - £75">1 Hour — £75</option>
                    <option value="2 Hours - £150">2 Hours — £150</option>
                    <option value="3 Hours - £220">3 Hours — £220</option>
                    <option value="Half A Day - £300">Half A Day — £300</option>
                    <option value="Overnight - £350">Overnight — £350</option>
                </select>

            </div>

            <div class="form-group">

                <label>Preferred Payment Method</label>

                <select name="payment_method" required>
                    <option value="">Choose payment method</option>
                    <option>Bank Transfer</option>
<option> Giftcard</option>                   
<option>PayPal</option>
                    <option>Other</option>
                </select>

            </div>

            <div class="age-check">
                <input type="checkbox" id="age" required>
                <label for="age">
                    I confirm that I am 18 years old or above.
                </label>
            </div>

            <button type="submit" class="submit-btn" id="submitBtn">
                SUBMIT MY BOOKING ❤️
            </button>

            <div id="successMessage" class="message success">
                ❤️ Your booking enquiry has been sent successfully!
            </div>

            <div id="errorMessage" class="message error">
                Sorry! Something went wrong. Please try again.
            </div>

        </form>

        <div class="notice">
            Please provide accurate information.
            Never share your bank password, PIN or confidential
            payment credentials.
            <br><br>
 <h3>Note:"STICK TO YOUR MAIL,RESPOSE WOULD BE SENT THROUGH YOUR MAIL"</h3>
        </div>

    </div>

    <div class="footer">
        © 2026 Marie Kate | Booking Enquiries
        <br>
        All Rights Reserved.
    </div>

</div>

<script>

const bookingForm = document.getElementById("bookingForm");
const submitBtn = document.getElementById("submitBtn");

bookingForm.addEventListener("submit", async function(event) {

    event.preventDefault();

    const successMessage = document.getElementById("successMessage");
    const errorMessage = document.getElementById("errorMessage");

    successMessage.style.display = "none";
    errorMessage.style.display = "none";

    submitBtn.disabled = true;
    submitBtn.innerText = "SENDING BOOKING...";

    try {

        await emailjs.sendForm(
            "service_lak8oed",
            "template_e8339hh",
            bookingForm
        );

        successMessage.style.display = "block";

        bookingForm.reset();

        submitBtn.innerText = "BOOKING SENT SUCCESSFULLY ❤️STICK TO YOUR MAIL,RESPOSE WOULD BE SENT THROUGH YOUR MAIL";

    } catch(error) {

        console.error("EmailJS Error:", error);

        errorMessage.style.display = "block";

        submitBtn.disabled = false;
        submitBtn.innerText = "SUBMIT MY BOOKING ❤️";

    }

});

</script>

</body>
</html>
