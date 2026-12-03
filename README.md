<html lang="kk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>PERIPHERAL QUEST – Компьютер құрылғылары әлемі</title>
<style>
:root{--bg1:#0a1030;--bg2:#2a0f55;--card:rgba(255,255,255,.08);--line:rgba(255,255,255,.18);--tx:#eef1ff;--mut:#a9b0d6;--ac:#43e0ff;--ac2:#b36bff;--ok:#2ecc71;--bad:#ff4d5e;--gold:#ffd04d;color-scheme:dark;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:border-box}
html,body{margin:0;min-height:100%}
body{font-family:"Trebuchet MS","Segoe UI",Roboto,Arial,sans-serif;color:var(--tx);background:linear-gradient(135deg,var(--bg1),var(--bg2) 60%,#12306e) fixed;min-height:100vh}
body::before{content:"";position:fixed;inset:0;background:radial-gradient(circle at 20% 20%,rgba(67,224,255,.15),transparent 40%),radial-gradient(circle at 80% 70%,rgba(179,107,255,.18),transparent 45%);pointer-events:none}
.wrap{position:relative;max-width:860px;margin:0 auto;padding:18px}
h1,h2,h3{margin:0}
.logo{font-size:clamp(34px,8vw,68px);font-weight:900;letter-spacing:2px;background:linear-gradient(90deg,var(--ac),var(--ac2));-webkit-background-clip:text;background-clip:text;color:transparent;text-align:center}
.sub{text-align:center;color:var(--mut);margin:6px 0 18px}
.card{background:var(--card);border:1px solid var(--line);border-radius:20px;padding:20px;backdrop-filter:blur(8px)}
.hide{display:none!important}
.icons{display:grid;grid-template-columns:repeat(6,1fr);gap:8px;margin:14px 0}
.icons span{font-size:clamp(26px,6vw,40px);text-align:center;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:8px 0;animation:fl 3s ease-in-out infinite}
.icons span:nth-child(2n){animation-delay:-1.2s}.icons span:nth-child(3n){animation-delay:-2s}
@keyframes fl{50%{transform:translateY(-6px)}}
input{width:100%;padding:14px;border-radius:12px;border:1px solid var(--line);background:rgba(0,0,0,.3);color:var(--tx);font-size:17px;margin:10px 0}
input:focus,button:focus-visible{outline:2px solid var(--ac);outline-offset:2px}
.btn{cursor:pointer;border:0;border-radius:14px;padding:14px 22px;font-size:17px;font-weight:700;color:#06122e;background:linear-gradient(90deg,var(--ac),var(--ac2));transition:transform .15s,box-shadow .15s}
.btn:hover{transform:translateY(-2px);box-shadow:0 8px 24px rgba(67,224,255,.35)}
.btn.big{width:100%;font-size:20px}
.top{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;font-weight:700}
.bar{height:12px;background:rgba(255,255,255,.12);border-radius:8px;overflow:hidden;margin:10px 0 16px}
.bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--ac),var(--ac2));transition:width .4s}
.lv{color:var(--ac);font-size:14px;margin-bottom:4px}
.q{font-size:clamp(19px,4.5vw,26px);font-weight:800;margin:6px 0 14px}
.pic{font-size:clamp(70px,22vw,120px);text-align:center;padding:10px;margin-bottom:12px;border-radius:18px;background:radial-gradient(circle,rgba(67,224,255,.2),transparent 70%);animation:pop .4s}
@keyframes pop{from{transform:scale(.7);opacity:0}}
.ans{display:grid;grid-template-columns:1fr 1fr;gap:10px}
@media(max-width:560px){.ans{grid-template-columns:1fr}}
.opt{cursor:pointer;text-align:left;padding:14px;border-radius:14px;border:1px solid var(--line);background:rgba(255,255,255,.07);color:var(--tx);font-size:16px;transition:.15s}
.opt:hover:not(:disabled){background:rgba(67,224,255,.18);transform:translateY(-2px)}
.opt.ok{background:rgba(46,204,113,.35);border-color:var(--ok)}
.opt.bad{background:rgba(255,77,94,.35);border-color:var(--bad);animation:sh .3s}
@keyframes sh{25%{transform:translateX(-6px)}75%{transform:translateX(6px)}}
.fb{margin-top:14px;padding:12px;border-radius:12px;font-weight:600}
.fb.ok{background:rgba(46,204,113,.2);border:1px solid var(--ok)}
.fb.bad{background:rgba(255,77,94,.2);border:1px solid var(--bad)}
.timer{font-size:22px;color:var(--gold)}
.stats{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin:14px 0}
.stat{background:rgba(0,0,0,.25);border-radius:14px;padding:12px;text-align:center}
.stat b{display:block;font-size:26px;color:var(--ac)}
.medal{font-size:90px;text-align:center;animation:pop .6s}
.rows{margin:10px 0;color:var(--mut)}
.rows div{display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px solid var(--line)}
.lvgrid{display:grid;gap:8px;margin-top:12px}
.lvgrid div{padding:10px 14px;border-radius:12px;background:rgba(255,255,255,.06);border:1px solid var(--line)}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div class="wrap">

<section id="home">
  <h1 class="logo">PERIPHERAL QUEST</h1>
  <p class="sub">Компьютер құрылғылары әлемі</p>
  <div class="card">
    <div class="icons"><span>⌨️</span><span>🖱️</span><span>🖥️</span><span>🖨️</span><span>📠</span><span>🔊</span><span>🎤</span><span>🎧</span><span>🕹️</span><span>🖌️</span><span>📷</span><span>💾</span></div>
    <p>Компьютердің 12 сыртқы құрылғысын, олардың қызметін, тарихын және өнертапқыштарын 5 деңгейде үйрен!</p>
    <label for="nm">Аты-жөнің:</label>
    <input id="nm" maxlength="40" placeholder="Мысалы: Аружан Серіков" autocomplete="off">
    <button class="btn big" id="start">🚀 Ойынды бастау</button>
  </div>
</section>

<section id="game" class="hide">
  <div class="top"><span id="pl"></span><span>⭐ <span id="sc">0</span></span><span class="timer hide" id="tm"></span></div>
  <div class="bar"><i id="pb"></i></div>
  <div class="card">
    <div class="lv" id="lv"></div>
    <div class="q" id="q"></div>
    <div class="pic hide" id="pic"></div>
    <div class="ans" id="ans"></div>
    <div id="fb"></div>
    <button class="btn big hide" id="next" style="margin-top:14px">Келесі ➜</button>
  </div>
</section>

<section id="inter" class="hide"><div class="card" id="interBox"></div></section>
<section id="end" class="hide"><div class="card" id="endBox"></div></section>

</div>
<script>
(function(){
"use strict";
// Құрылғылар: атауы, белгішесі, жылы, кезеңі, өнертапқышы, қызметі
var D=[
{n:"Пернетақта",i:"⌨️",y:"1868 жыл",h:"Кристофер Шоулз және әріптестері",f:"Мәтін мен команданы енгізу"},
{n:"Тінтуір",i:"🖱️",y:"1964 жыл",h:"Дуглас Энгельбарт және Билл Инглиш",f:"Меңзерді басқару"},
{n:"Монитор",i:"🖥️",y:"1897 жыл",h:"Карл Фердинанд Браун",f:"Ақпаратты экранға шығару"},
{n:"Принтер",i:"🖨️",y:"",h:"",f:"Ақпаратты қағазға шығару"},
{n:"Сканер",i:"📠",y:"1957 жыл",h:"Рассел Кирш және әріптестері",f:"Қағаздағы ақпаратты цифрлау"},
{n:"Динамик",i:"🔊",y:"1874–1877 жылдар",h:"",f:"Дыбысты шығару"},
{n:"Микрофон",i:"🎤",y:"1878 жыл",h:"Дэвид Эдвард Хьюз",f:"Дыбысты қабылдау"},
{n:"Құлаққап",i:"🎧",y:"1910 жыл",h:"Натаниэль Болдуин",f:"Дыбысты жеке тыңдау"},
{n:"Джойстик",i:"🕹️",y:"",h:"",f:"Ойындарда объектіні басқару"},
{n:"Графикалық планшет",i:"🖌️",y:"1957 жыл",h:"",f:"Қолмен сурет салу және жазу"},
{n:"Веб-камера",i:"📷",y:"1991 жыл",h:"",f:"Бейне түсіру және бейнеқоңырау"},
{n:"Флеш-жад",i:"💾",y:"1999–2000 жылдар",h:"",f:"Файлдарды сақтау"}
];
function $(id){return document.getElementById(id)}
function shuf(a){a=a.slice();for(var i=a.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1)),t=a[i];a[i]=a[j];a[j]=t}return a}
function uniq(a){return a.filter(function(v,i){return a.indexOf(v)===i})}
function opts(correct,pool){var w=shuf(uniq(pool).filter(function(x){return x!==correct})).slice(0,3);return shuf(w.concat([correct]))}

var withY=D.filter(function(d){return d.y}),withH=D.filter(function(d){return d.h});
var allN=D.map(function(d){return d.n}),allY=withY.map(function(d){return d.y}),allH=withH.map(function(d){return d.h}),allF=D.map(function(d){return d.f});

function qs(level){
  var out=[];
  if(level===0)D.forEach(function(d){out.push({t:"Бұл қандай құрылғы?",pic:d.i,a:d.n,o:opts(d.n,allN),e:"Бұл — "+d.n+": "+d.f.toLowerCase()+"."})});
  if(level===1)withY.forEach(function(d){out.push({t:d.n+" қай жылы (кезеңде) пайда болды?",pic:d.i,a:d.y,o:opts(d.y,allY),e:d.n+" — "+d.y+"."})});
  if(level===2)withH.forEach(function(d){out.push({t:d.n+" құрылғысын кім ойлап тапты?",pic:d.i,a:d.h,o:opts(d.h,allH),e:d.n+" — "+d.h+"."})});
  if(level===3)D.forEach(function(d){out.push({t:"«"+d.f+"» — қай құрылғының қызметі?",pic:"",a:d.n,o:opts(d.n,allN),e:d.f+" — "+d.n+" қызметі."})});
  if(level===4){
    var all=[];qs(0).forEach(function(x){all.push(x)});qs(1).forEach(function(x){all.push(x)});qs(2).forEach(function(x){all.push(x)});qs(3).forEach(function(x){all.push(x)});
    return shuf(all).slice(0,10);
  }
  return shuf(out);
}
var LV=[
 {t:"1-деңгей: Құрылғыны таны!",n:10},
 {t:"2-деңгей: Тарихты тап!",n:10},
 {t:"3-деңгей: Кім ойлап тапты?",n:6},
 {t:"4-деңгей: Қызметін анықта!",n:12},
 {t:"5-деңгей: Жылдам тест",n:10}
];
var S;
function reset(){S={name:"",lv:0,qi:0,score:0,streak:0,ok:0,bad:0,res:[0,0,0,0,0],tot:[0,0,0,0,0],list:[],locked:false,tmr:null,left:15}}
reset();

// Дыбыс
var AC=null;
function beep(good){try{AC=AC||new (window.AudioContext||window.webkitAudioContext)();var o=AC.createOscillator(),g=AC.createGain();o.connect(g);g.connect(AC.destination);o.type=good?"sine":"sawtooth";var t=AC.currentTime;if(good){o.frequency.setValueAtTime(660,t);o.frequency.setValueAtTime(990,t+.1)}else{o.frequency.setValueAtTime(220,t);o.frequency.setValueAtTime(150,t+.15)}g.gain.setValueAtTime(.15,t);g.gain.exponentialRampToValueAtTime(.001,t+.35);o.start(t);o.stop(t+.35)}catch(e){}}

function show(id){["home","game","inter","end"].forEach(function(s){$(s).classList.toggle("hide",s!==id)});window.scrollTo(0,0)}

$("start").onclick=function(){
  var v=$("nm").value.trim();
  if(!v){$("nm").focus();$("nm").placeholder="Алдымен атыңды жаз!";return}
  reset();S.name=v;S.lv=0;beep(true);startLevel();
};
$("nm").onkeydown=function(e){if(e.key==="Enter")$("start").click()};

function startLevel(){
  S.list=qs(S.lv);S.qi=0;S.tot[S.lv]=S.list.length;
  $("pl").textContent="👤 "+S.name;
  $("tm").classList.toggle("hide",S.lv!==4);
  show("game");render();
}
function totalQ(){return S.tot.reduce(function(a,b){return a+b},0)}
function render(){
  clearInterval(S.tmr);S.locked=false;
  var q=S.list[S.qi];
  $("lv").textContent=LV[S.lv].t+" • "+(S.qi+1)+"/"+S.list.length;
  $("q").textContent=q.t;
  var p=$("pic");if(q.pic){p.textContent=q.pic;p.classList.remove("hide");p.style.animation="none";void p.offsetWidth;p.style.animation=""}else p.classList.add("hide");
  var box=$("ans");box.innerHTML="";
  q.o.forEach(function(o){var b=document.createElement("button");b.className="opt";b.textContent=o;b.onclick=function(){answer(o,b)};box.appendChild(b)});
  $("fb").innerHTML="";$("next").classList.add("hide");
  $("sc").textContent=S.score;
  $("pb").style.width=(S.lv*20+S.qi/S.list.length*20)+"%";
  if(S.lv===4){S.left=15;$("tm").textContent="⏱ 15";S.tmr=setInterval(function(){S.left--;$("tm").textContent="⏱ "+S.left;if(S.left<=0){clearInterval(S.tmr);answer(null,null)}},1000)}
}
function answer(o,btn){
  if(S.locked)return;S.locked=true;clearInterval(S.tmr);
  var q=S.list[S.qi],good=o===q.a,fb=$("fb");
  [].forEach.call($("ans").children,function(b){b.disabled=true;if(b.textContent===q.a)b.classList.add("ok")});
  if(good){
    S.ok++;S.res[S.lv]++;S.streak++;S.score+=10;var m="✅ Дұрыс! +10 ұпай";
    if(S.streak%3===0){S.score+=20;m+=" 🔥 Қатарынан 3 жауап: +20 бонус!"}
    fb.className="fb ok";fb.textContent=m;
  }else{
    S.bad++;S.streak=0;if(btn)btn.classList.add("bad");
    fb.className="fb bad";fb.textContent=(o===null?"⏰ Уақыт бітті! ":"❌ Қате. ")+"Дұрыс жауап: "+q.a+". "+q.e;
  }
  beep(good);$("sc").textContent=S.score;
  var n=$("next");n.classList.remove("hide");n.textContent=(S.qi+1<S.list.length)?"Келесі ➜":(S.lv<4?"Деңгейді аяқтау ➜":"Нәтижені көру 🏆");n.focus();
}
$("next").onclick=function(){
  S.qi++;
  if(S.qi<S.list.length){render();return}
  $("pb").style.width=(S.lv+1)*20+"%";
  if(S.lv<4)interlude();else finish();
};
function interlude(){
  var r=S.res[S.lv],t=S.tot[S.lv];
  $("interBox").innerHTML='<h2>'+LV[S.lv].t+' — аяқталды! 🎉</h2><div class="stats"><div class="stat"><b>'+r+'/'+t+'</b>дұрыс жауап</div><div class="stat"><b>'+S.score+'</b>жалпы ұпай</div></div><p style="color:var(--mut)">Келесі деңгей ашылды: <b style="color:var(--ac)">'+LV[S.lv+1].t+'</b></p><button class="btn big" id="go">Жалғастыру ➜</button>';
  show("inter");
  $("go").onclick=function(){S.lv++;startLevel()};
}
function finish(){
  var T=totalQ(),pct=Math.round(S.ok/T*100),medal,mn;
  if(pct>=85){medal="🥇";mn="Алтын"}else if(pct>=60){medal="🥈";mn="Күміс"}else{medal="🥉";mn="Қола"}
  var rows="";LV.forEach(function(l,i){rows+="<div><span>"+l.t+"</span><b>"+S.res[i]+"/"+S.tot[i]+"</b></div>"});
  $("endBox").innerHTML='<h2 style="text-align:center">'+S.name+', құттықтаймыз!</h2><div class="medal">'+medal+'</div><h3 style="text-align:center;color:var(--gold)">'+mn+' марапат</h3><div class="stats"><div class="stat"><b>'+S.score+'</b>жинаған ұпай</div><div class="stat"><b>'+pct+'%</b>нәтиже</div><div class="stat"><b>'+S.ok+'</b>дұрыс жауап</div><div class="stat"><b>'+S.bad+'</b>қате жауап</div></div><div class="rows">'+rows+'</div><button class="btn big" id="again">🔁 Қайта ойнау</button>';
  $("pb").style.width="100%";show("end");beep(true);
  $("again").onclick=function(){var n=S.name;reset();S.name=n;$("nm").value=n;show("home")};
}
})();
</script>
</body>
</html>
