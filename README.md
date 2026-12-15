# birthday-surprise

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#260b19">
<title>For My Favourite Girl ❤️</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Great+Vibes&family=Montserrat:wght@300;400;500&display=swap');

*{box-sizing:border-box;margin:0;padding:0}

body{
 background:radial-gradient(ellipse at top,#542039,#260b19 65%,#160710);
 color:#fff5ee;
 font-family:Montserrat,sans-serif;
 min-height:100vh;
 overflow-x:hidden;
}

.stars{
 position:fixed;inset:0;pointer-events:none;
 background-image:
 radial-gradient(1px 1px at 15% 20%,#f6d8b7 99%,transparent),
 radial-gradient(1px 1px at 70% 30%,#fff 99%,transparent),
 radial-gradient(2px 2px at 40% 75%,#d8a86e 99%,transparent),
 radial-gradient(1px 1px at 85% 85%,#fff 99%,transparent);
 background-size:180px 180px;
 opacity:.45;animation:twinkle 5s infinite alternate;
}
@keyframes twinkle{to{opacity:.85}}

main{
 position:relative;z-index:1;
 width:min(680px,92%);
 margin:auto;text-align:center;
 padding:65px 0 55px;
}

.eyebrow{
 color:#d8b47e;letter-spacing:5px;
 font-size:10px;text-transform:uppercase;
}

h1{
 font-family:'Great Vibes',cursive;
 font-size:clamp(48px,12vw,86px);
 font-weight:400;color:#edc7cf;
 margin:22px 0 10px;
 text-shadow:0 0 30px #e5a7ba55;
}

.subtitle{
 font-family:'Cormorant Garamond',serif;
 font-size:22px;color:#f4d9ca;
 font-style:italic;
}

.ornament{color:#c9a36d;font-size:22px;margin:25px 0}

.timer{
 display:grid;grid-template-columns:repeat(4,1fr);
 gap:10px;margin:35px 0 20px;
}
.timebox{
 padding:17px 5px;
 border:1px solid #c8a16c66;
 background:#ffffff08;
 border-radius:13px;
 backdrop-filter:blur(8px);
}
.timebox strong{
 display:block;font-family:'Cormorant Garamond',serif;
 font-size:clamp(30px,7vw,43px);
 font-weight:400;color:#f2d6a4;
}
.timebox span{
 font-size:9px;letter-spacing:2px;
 color:#d7b7ad;text-transform:uppercase;
}

.counttext{font-size:12px;color:#e4c9c4;line-height:1.8}

.hidden{display:none!important}

button{
 border:1px solid #d6b17b;
 background:linear-gradient(135deg,#d6b17b,#a77843);
 color:#29111c;padding:15px 27px;
 border-radius:30px;font-family:Montserrat,sans-serif;
 font-size:11px;letter-spacing:2px;
 text-transform:uppercase;cursor:pointer;
 margin:22px 0;
 transition:.3s;
}
button:hover{transform:translateY(-3px);box-shadow:0 8px 25px #d6b17b55}

.envelope{
 width:150px;height:110px;margin:30px auto;
 position:relative;background:#9e5369;
 border-radius:5px;cursor:pointer;
 box-shadow:0 12px 35px #0006;
}
.envelope:before{
 content:"";position:absolute;inset:0;
 background:#c17d8d;clip-path:polygon(0 0,100% 0,50% 58%);
}
.envelope:after{
 content:"♥";position:absolute;top:43px;left:0;right:0;
 color:#f5d9b1;font-size:25px;
}

.letter{
 text-align:left;background:#fff8ed;
 color:#532b39;padding:30px 25px;
 border-radius:5px;line-height:1.9;
 font-family:'Cormorant Garamond',serif;
 font-size:20px;box-shadow:0 15px 50px #0005;
 margin:25px auto;
}
.letter h2{
 font-family:'Great Vibes',cursive;
 font-size:42px;font-weight:400;color:#8d4056;
 text-align:center;margin-bottom:15px;
}
.letter p{margin-bottom:14px}
.signature{text-align:right;font-style:italic;color:#94566a}

.memories{
 display:grid;grid-template-columns:repeat(2,1fr);
 gap:12px;margin:30px 0;
}
.memory{
 min-height:125px;border:1px solid #c8a16c66;
 border-radius:12px;padding:20px 10px;
 background:linear-gradient(145deg,#73334d88,#3b142b);
 display:flex;flex-direction:column;
 justify-content:center;align-items:center;gap:10px;
}
.memory span{font-size:29px}
.memory p{font-family:'Cormorant Garamond',serif;font-size:18px}

.footer{color:#d3a9a9;font-size:11px;margin-top:40px;letter-spacing:1px}
#surprise{animation:appear 1.4s ease}
@keyframes appear{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:translateY(0)}}

@media(max-width:390px){
 main{padding-top:45px}
 .timer{gap:6px}
 .timebox{padding:13px 2px}
 .timebox span{letter-spacing:1px;font-size:8px}
}
</style>
</head>

<body>
<div class="stars"></div>

<main>
 <div class="eyebrow">A little world made just for you</div>

 <h1>For My Favourite Girl</h1>
 <div class="subtitle">Something beautiful is waiting for you...</div>

 <div class="ornament">✧ ── ♡ ── ✧</div>

 <section id="locked">
  <p class="counttext">Counting down to celebrating you, my love. ❤️</p>

  <div class="timer">
   <div class="timebox"><strong id="days">00</strong><span>Days</span></div>
   <div class="timebox"><strong id="hours">00</strong><span>Hours</span></div>
   <div class="timebox"><strong id="minutes">00</strong><span>Minutes</span></div>
   <div class="timebox"><strong id="seconds">00</strong><span>Seconds</span></div>
  </div>

  <p class="counttext" id="timerMessage">
   Your special moment is getting closer. 🌹
  </p>
 </section>

 <section id="surprise" class="hidden">
  <div class="ornament">♡</div>
  <p class="subtitle">Today, the world celebrates you.</p>

  <div class="envelope" onclick="openLetter()" title="Open your letter"></div>
  <p class="counttext">A little something from my heart. Tap the envelope. 💌</p>

  <div id="letter" class="letter hidden">
   <h2>Happy Birthday, My Love</h2>
   <p>My beautiful girl, ❤️</p>
   <p>If I could give you one thing in this world, it would be the ability to see yourself through my eyes. Maybe then you'd understand how incredibly special you are, how beautiful your soul is, and how much happiness your existence brings into my life.</p>
   <p>I hope this new year brings you everything your heart has ever wished for. May you always have reasons to smile, dreams to chase and love surrounding you.</p>
   <p>We've had our little storms and disagreements, but through it all, one thing has never changed: how much you mean to me.</p>
   <p>I don't just celebrate the day you were born; I celebrate the day the world became more beautiful because you came into it.</p>
   <p>Keep smiling, keep shining, and never forget how precious you are to me.</p>
   <p>If I had to choose all over again, I'd still choose you. Today, tomorrow, and in every lifetime. ❤️</p>
   <p class="signature">Forever cheering for you. 🌹</p>
  </div>

  <div class="ornament">✧ A FEW LITTLE REMINDERS ✧</div>

  <div class="memories">
   <div class="memory"><span>🌹</span><p>You are beautiful.</p></div>
   <div class="memory"><span>✨</span><p>You are one of a kind.</p></div>
   <div class="memory"><span>❤️</span><p>You are deeply loved.</p></div>
   <div class="memory"><span>🌙</span><p>You are my favourite person.</p></div>
  </div>

  <button onclick="showMessage()">One more thing...</button>
  <p id="extra" class="subtitle hidden">No matter how many birthdays pass, I'll always be grateful that this world has you. ❤️</p>
 </section>

 <div class="footer">MADE WITH LOVE, JUST FOR YOU ♥</div>
</main>

<script>
const birthday = new Date("2027-01-16T00:00:00-08:00");

function updateCountdown(){
 const now = new Date();
 const difference = birthday.getTime() - now.getTime();

 if(difference <= 0){
  document.getElementById("locked").classList.add("hidden");
  document.getElementById("surprise").classList.remove("hidden");
  return;
 }

 const days = Math.floor(difference / 86400000);
 const hours = Math.floor((difference % 86400000) / 3600000);
 const minutes = Math.floor((difference % 3600000) / 60000);
 const seconds = Math.floor((difference % 60000) / 1000);

 document.getElementById("days").textContent=String(days).padStart(2,"0");
 document.getElementById("hours").textContent=String(hours).padStart(2,"0");
 document.getElementById("minutes").textContent=String(minutes).padStart(2,"0");
 document.getElementById("seconds").textContent=String(seconds).padStart(2,"0");
}

function openLetter(){
 document.getElementById("letter").classList.remove("hidden");
 document.getElementById("letter").scrollIntoView({behavior:"smooth",block:"center"});
}

function showMessage(){
 document.getElementById("extra").classList.remove("hidden");
}

updateCountdown();
setInterval(updateCountdown,1000);
</script>
</body>
</html>
