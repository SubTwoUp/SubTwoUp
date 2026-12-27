
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<meta name="theme-color" content="#111018">
<title>SubTwoUp</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#111018;color:#f8f6ff;font-family:Arial,sans-serif;padding-bottom:85px}
header{height:68px;padding:0 18px;display:flex;align-items:center;justify-content:space-between}
.logo{font-size:25px;font-weight:900;letter-spacing:-1px}
.logo span{color:#9868ff}
.avatar{width:39px;height:39px;border-radius:50%;background:#34234d;display:grid;place-items:center}
main{padding:5px 16px}
.page{display:none;animation:fade .22s}
.page.active{display:block}
@keyframes fade{from{opacity:0;transform:translateY(7px)}to{opacity:1;transform:translateY(0)}}
.muted{color:#958da4;font-size:12px}
.balance{padding:20px;border:1px solid #44305f;border-radius:17px;background:linear-gradient(125deg,#302044,#191621);margin-bottom:23px}
.amount{font-size:30px;font-weight:800;margin:9px 0 15px}
.row{display:flex;gap:10px}
button{border:0;border-radius:11px;background:#8252d6;color:white;font-weight:bold;padding:13px;cursor:pointer}
.row button{flex:1}
.secondary{background:#30283b;color:#ded0f4}
h3{font-size:18px;margin:22px 0 13px}
.games{display:grid;grid-template-columns:1fr 1fr;gap:11px}
.game{height:155px;background:#1d1a26;border:1px solid #30283b;border-radius:15px;overflow:hidden;position:relative;cursor:pointer}
.game-art{height:105px;display:grid;place-items:center;overflow:hidden;background:radial-gradient(circle,#38215c,#171420 75%)}
.game-art svg{width:100%;height:100%}
.game-info{padding:8px 12px}
.gname{font-size:14px;font-weight:800}
.gdesc{font-size:11px;color:#958da4;margin-top:3px}
.game:active{transform:scale(.98)}
.panel{background:#1d1a26;border:1px solid #30283b;border-radius:16px;padding:16px;margin-top:15px}
.giftgrid{display:grid;grid-template-columns:1fr 1fr;gap:11px}
.gift{background:#211c2c;border:1px solid #392c4b;border-radius:14px;padding:12px;text-align:center}
.gift img{width:85px;height:85px;object-fit:contain}
.gift .emoji{font-size:55px;height:85px;display:grid;place-items:center}
.gift b{font-size:13px}
.nav{position:fixed;bottom:0;left:0;right:0;display:flex;justify-content:space-around;background:#191620;border-top:1px solid #30283b;padding:12px 0 calc(12px + env(safe-area-inset-bottom));z-index:5}
.nav button{background:transparent;color:#938ba1;font-size:11px;padding:4px 8px;line-height:1.7}
.nav button.active{color:#b18aff}
.nav span{display:block;font-size:19px}
input{width:100%;padding:13px;background:#15121d;border:1px solid #40334f;border-radius:10px;color:white;margin:10px 0}
#gameResult{text-align:center;font-size:24px;font-weight:bold;padding:20px 0}
.game-stage{height:240px;background:radial-gradient(circle at center,#35204e,#15121d 70%);border-radius:15px;overflow:hidden;position:relative;display:grid;place-items:center}
.rocket{font-size:75px;animation:fly 2s ease-in-out infinite alternate}
@keyframes fly{0%{transform:translate(-15px,15px) rotate(-12deg)}100%{transform:translate(25px,-45px) rotate(-12deg)}}
.multip{font-size:45px;font-weight:900;color:#b38aff;text-shadow:0 0 25px #8955ff}
.wheel{font-size:125px;display:inline-block}
.spinning{animation:spin 2.5s cubic-bezier(.15,.7,.2,1) forwards}
@keyframes spin{to{transform:rotate(1800deg)}}
.chest{font-size:95px;display:inline-block}
.opening{animation:openChest .7s ease}
@keyframes openChest{0%,100%{transform:scale(1)}50%{transform:scale(1.3) rotate(-8deg)}}
.crystal{font-size:45px;display:inline-block;animation:shine 1.5s infinite alternate}
@keyframes shine{from{filter:drop-shadow(0 0 3px #8a64ff)}to{filter:drop-shadow(0 0 16px #58caff)}}
.notice{font-size:11px;line-height:1.5;color:#a49bae}
</style>
</head>
<body>
<header>
 <div class="logo">Sub<span>Two</span>Up</div>
 <div class="avatar" id="avatar">S</div>
</header>

<main>
<section id="home" class="page active">
 <div class="balance">
  <div class="muted">ТВОЙ ДЕМО-БАЛАНС</div>
  <div class="amount" id="balance">12 500 PTS</div>
  <div class="row">
   <button onclick="alert('Демо-режим')">Пополнить</button>
   <button class="secondary" onclick="alert('Демо-режим')">Вывести</button>
  </div>
 </div>
 <div class="muted">ДОБРО ПОЖАЛОВАТЬ В SUBTWOUP</div>
 <h3>Популярные игры</h3>
 <div class="games">
  <div class="game" onclick="openGame('Crash')">
   <div class="game-art">
    <svg viewBox="0 0 180 110">
     <defs><linearGradient id="fire"><stop stop-color="#ffb5ff"/><stop offset="1" stop-color="#843bff"/></linearGradient></defs>
     <path d="M75 100 Q65 72 92 42 Q110 22 120 12 Q133 42 110 67 Q92 88 75 100" fill="#aa69ff" opacity=".3"/>
     <path d="M84 95 Q72 72 96 48" stroke="url(#fire)" stroke-width="8" fill="none" stroke-linecap="round"/>
     <g transform="translate(113 40) rotate(38)">
      <path d="M0 -29 Q21 -7 0 24 Q-21 -7 0 -29" fill="#d9c3ff" stroke="#9861ff" stroke-width="3"/>
      <circle cy="-3" r="7" fill="#6529b9"/>
      <path d="M-9 13 L-19 29 L-4 23 M9 13 L19 29 L4 23" fill="#9b55ff"/>
     </g>
     <path d="M10 92 Q48 70 65 78 T100 55" stroke="#9e68ff" stroke-width="2" fill="none" opacity=".5"/>
    </svg>
   </div>
   <div class="game-info"><div class="gname">CRASH</div><div class="gdesc">Поймай множитель</div></div>
  </div>
  <div class="game" onclick="openGame('Mines')">
   <div class="game-art"><svg viewBox="0 0 180 110">
    <path d="M90 13 L124 55 L90 95 L56 55Z" fill="#45baff" stroke="#b2eaff" stroke-width="3"/>
    <path d="M90 13 L90 95 L56 55Z" fill="#2378d9"/>
    <path d="M90 13 L124 55 L90 95" fill="#83d8ff" opacity=".6"/>
    <g fill="#6744a0"><path d="M20 70 L36 48 L53 70 L36 91Z"/><path d="M140 25 L153 8 L168 26 L153 44Z"/></g>
   </svg></div>
   <div class="game-info"><div class="gname">MINES</div><div class="gdesc">Найди кристаллы</div></div>
  </div>
  <div class="game" onclick="openGame('Cases')">
   <div class="game-art"><svg viewBox="0 0 180 110">
    <path d="M35 42 L54 25 L128 25 L148 42 L140 90 L40 90Z" fill="#6539a0" stroke="#bb8aff" stroke-width="3"/>
    <path d="M35 42 L54 25 L128 25 L148 42Z" fill="#a16bff"/>
    <path d="M78 42 H103 V90 H78Z" fill="#eab84d"/>
    <path d="M88 51 H94 V73 H88Z" fill="#fff1a7"/>
    <path d="M25 92 H155" stroke="#a16bff" stroke-width="4"/>
   </svg></div>
   <div class="game-info"><div class="gname">CASES</div><div class="gdesc">Открой кейс</div></div>
  </div>
  <div class="game" onclick="openGame('Roulette')">
   <div class="game-art"><svg viewBox="0 0 180 110">
    <ellipse cx="90" cy="58" rx="70" ry="40" fill="#6c3e9b" stroke="#d6a64f" stroke-width="4"/>
    <ellipse cx="90" cy="58" rx="56" ry="30" fill="#20172f" stroke="#a57aff" stroke-width="3"/>
    <path d="M90 29 V87 M34 58 H146 M51 37 L129 79 M51 79 L129 37" stroke="#d4a84e" stroke-width="3"/>
    <circle cx="90" cy="58" r="12" fill="#e6b951"/>
    <circle cx="90" cy="58" r="5" fill="#fff0b0"/>
   </svg></div>
   <div class="game-info"><div class="gname">ROULETTE</div><div class="gdesc">Колесо удачи</div></div>
  </div>
 </div>
 <div class="panel">
  <div class="muted">TELEGRAM COLLECTION</div>
  <h3>Коллекционные подарки</h3>
  <button onclick="showPage('gifts')">Открыть каталог NFT</button>
 </div>
</section>

<section id="games" class="page">
 <h3>Все игры</h3>
 <div class="games">
  <div class="game" onclick="openGame('Crash')"><div class="game-art">🚀</div><div class="game-info"><b>CRASH</b></div></div>
  <div class="game" onclick="openGame('Mines')"><div class="game-art">💎</div><div class="game-info"><b>MINES</b></div></div>
  <div class="game" onclick="openGame('Cases')"><div class="game-art">🎁</div><div class="game-info"><b>CASES</b></div></div>
  <div class="game" onclick="openGame('Roulette')"><div class="game-art">🎡</div><div class="game-info"><b>ROULETTE</b></div></div>
 </div>
</section>

<section id="gifts" class="page">
 <h3>Telegram NFT Gifts</h3>
 <p class="muted">Каталог коллекционных подарков Telegram.</p>
 <div class="panel">
  <div class="giftgrid">
   <div class="gift"><div class="emoji">🌹</div><b>Rose</b><p class="muted">Telegram Gift</p></div>
   <div class="gift"><div class="emoji">🎂</div><b>Homemade Cake</b><p class="muted">Telegram Gift</p></div>
   <div class="gift"><div class="emoji">🐰</div><b>Jelly Bunny</b><p class="muted">Telegram Gift</p></div>
   <div class="gift"><div class="emoji">🎩</div><b>Top Hat</b><p class="muted">Telegram Gift</p></div>
  </div>
  <p class="notice">Это временные иллюстрации, а не фотографии реальных NFT. В следующем этапе подключим реальные изображения и данные каталога Telegram.</p>
 </div>
</section>

<section id="profile" class="page">
 <h3>Профиль</h3>
 <div class="panel">
  <div class="avatar">S</div>
  <h3>Игрок SubTwoUp</h3>
  <div class="muted">LEVEL 1 · NOVICE</div>
 </div>
 <div class="panel">
  <b>Демо-баланс: <span id="profileBalance">12 500</span> PTS</b>
  <p class="muted">История операций</p>
  <div id="history" class="muted">Пока операций нет.</div>
 </div>
</section>

<section id="game" class="page">
 <button class="secondary" onclick="showPage('games')">← Назад</button>
 <h3 id="gameTitle">CRASH</h3>
 <div class="panel">
  <div class="game-stage" id="stage">
   <div id="gameVisual" class="rocket">🚀</div>
  </div>
  <div id="gameResult">ДЕМО-РАУНД</div>
  <button style="width:100%" onclick="playDemo()">Запустить анимацию</button>
  <p class="notice">Демонстрационная механика без денежных ставок и вывода призов.</p>
 </div>
</section>
</main>

<nav class="nav">
 <button class="active" onclick="showPage('home',this)"><span>⌂</span>Главная</button>
 <button onclick="showPage('games',this)"><span>♧</span>Игры</button>
 <button onclick="showPage('gifts',this)"><span>◇</span>Подарки</button>
 <button onclick="showPage('profile',this)"><span>♙</span>Профиль</button>
</nav>

<script>
let points=12500,currentGame='Crash',busy=false;
const $=id=>document.getElementById(id);

function update(){
 $('balance').textContent=points.toLocaleString('ru-RU')+' PTS';
 $('profileBalance').textContent=points.toLocaleString('ru-RU');
}
function showPage(id,btn){
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 $(id).classList.add('active');
 document.querySelectorAll('.nav button').forEach(b=>b.classList.remove('active'));
 if(btn)btn.classList.add('active');
}
function openGame(name){
 currentGame=name;
 $('gameTitle').textContent=name.toUpperCase();
 $('gameVisual').className='';
 $('gameVisual').textContent='';
 if(name==='Crash'){
  $('gameVisual').textContent='🚀';
  $('gameVisual').className='rocket';
 }
 if(name==='Mines'){
  $('gameVisual').textContent='💎';
  $('gameVisual').className='crystal';
 }
 if(name==='Cases'){
  $('gameVisual').textContent='🎁';
  $('gameVisual').className='chest';
 }
 if(name==='Roulette'){
  $('gameVisual').textContent='🎡';
  $('gameVisual').className='wheel';
 }
 $('gameResult').textContent='ДЕМО-РАУНД';
 showPage('game');
}
function playDemo(){
 if(busy)return;
 busy=true;
 const visual=$('gameVisual');
 const result=$('gameResult');
 visual.classList.remove('spinning','opening');
 void visual.offsetWidth;
 if(currentGame==='Crash'){
  visual.className='rocket';
  result.textContent='1.00x';
  let x=1;
  let timer=setInterval(()=>{
   x+=.17;
   result.textContent=x.toFixed(2)+'x';
   if(x>=2.7){
    clearInterval(timer);
    result.textContent='РАУНД ЗАВЕРШЁН';
    busy=false;
   }
  },180);
 }else{
  if(currentGame==='Roulette')visual.classList.add('spinning');
  if(currentGame==='Cases')visual.classList.add('opening');
  if(currentGame==='Mines')visual.classList.add('crystal');
  result.textContent='Анимация...';
  setTimeout(()=>{
   result.textContent='ДЕМО ЗАВЕРШЕНО';
   busy=false;
  },2500);
 }
}
update();
</script>
</body>
</html>
