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
.hide{display:none!important}.ru{display:block;font-size:.78em;font-weight:400;opacity:.8;margin-top:2px}.lang{display:flex;gap:8px;justify-content:center;margin-bottom:8px}.lb{cursor:pointer;border:1px solid var(--line);background:var(--card);color:var(--tx);border-radius:12px;padding:8px 14px;font-size:15px}.lb.on{background:linear-gradient(90deg,var(--ac),var(--ac2));color:#06122e;font-weight:700}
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
  <p class="sub" id="sub"></p>
  <div class="card">
    <div class="icons"><span>⌨️</span><span>🖱️</span><span>🖥️</span><span>🖨️</span><span>📠</span><span>🔊</span><span>🎤</span><span>🎧</span><span>🕹️</span><span>🖌️</span><span>📷</span><span>💾</span></div>
    <p id="intro"></p>
    <label for="nm" id="nmL"></label>
    <input id="nm" maxlength="40" autocomplete="off">
    <button class="btn big" id="start"></button>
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

// n: атауы, y: жыл, h: өнертапқыш, f: қызметі, d: сипаттама  [kk, ru]
var D=[
{n:["Пернетақта","Клавиатура"],i:"⌨️",y:"1868",h:["Кристофер Шоулз және әріптестері","Кристофер Шоулз и коллеги"],f:["Мәтін мен команданы енгізу","Ввод текста и команд"],d:["Әріптер, сандар мен таңбалар жазылған пернелері бар, мәтін теруге арналған құрылғы","Устройство с клавишами букв, цифр и символов для набора текста"]},
{n:["Тінтуір","Мышь"],i:"🖱️",y:"1964",h:["Дуглас Энгельбарт және Билл Инглиш","Дуглас Энгельбарт и Билл Инглиш"],f:["Меңзерді басқару","Управление курсором"],d:["Қолмен жылжытып, экрандағы меңзерді басқаратын, түймелері бар шағын құрылғы","Небольшое устройство с кнопками, которое двигают рукой, управляя курсором на экране"]},
{n:["Монитор","Монитор"],i:"🖥️",y:"1897",h:["Карл Фердинанд Браун","Карл Фердинанд Браун"],f:["Ақпаратты экранға шығару","Вывод информации на экран"],d:["Компьютердегі суретті, мәтінді және бейнені көрсететін экран","Экран, который показывает изображение, текст и видео компьютера"]},
{n:["Принтер","Принтер"],i:"🖨️",y:"",h:["",""],f:["Ақпаратты қағазға шығару","Вывод информации на бумагу"],d:["Компьютердегі құжат пен суретті қағазға басып шығаратын құрылғы","Устройство, печатающее документы и изображения на бумаге"]},
{n:["Сканер","Сканер"],i:"📠",y:"1957",h:["Рассел Кирш және әріптестері","Рассел Кирш и коллеги"],f:["Қағаздағы ақпаратты цифрлау","Оцифровка информации с бумаги"],d:["Қағаздағы сурет пен мәтінді компьютерге көшіріп, цифрлық файлға айналдырады","Копирует изображение и текст с бумаги в компьютер в виде цифрового файла"]},
{n:["Динамик","Динамик"],i:"🔊",y:"1874–1877",h:["",""],f:["Дыбысты шығару","Воспроизведение звука"],d:["Компьютерден шыққан музыка мен дыбысты бөлмеге естілетіндей шығарады","Воспроизводит музыку и звук компьютера так, чтобы слышно было в комнате"]},
{n:["Микрофон","Микрофон"],i:"🎤",y:"1878",h:["Дэвид Эдвард Хьюз","Дэвид Эдвард Хьюз"],f:["Дыбысты қабылдау","Приём звука"],d:["Дауысты қабылдап, компьютерге жазуға мүмкіндік береді","Принимает голос и позволяет записывать его в компьютер"]},
{n:["Құлаққап","Наушники"],i:"🎧",y:"1910",h:["Натаниэль Болдуин","Натаниэль Болдуин"],f:["Дыбысты жеке тыңдау","Личное прослушивание звука"],d:["Құлаққа тағып, дыбысты басқаларға кедергі жасамай тыңдауға арналған","Надеваются на уши, чтобы слушать звук, не мешая другим"]},
{n:["Джойстик","Джойстик"],i:"🕹️",y:"",h:["",""],f:["Ойындарда объектіні басқару","Управление объектом в играх"],d:["Тұтқасы мен түймелері бар, ойындағы кейіпкер мен көлікті басқаратын құрылғы","Устройство с рычагом и кнопками для управления героем или машиной в играх"]},
{n:["Графикалық планшет","Графический планшет"],i:"🖌️",y:"1957",h:["",""],f:["Қолмен сурет салу және жазу","Рисование и письмо от руки"],d:["Арнайы қаламмен бетіне сурет салып, жазуға болатын жалпақ тақтайша","Плоская панель, на которой специальным пером рисуют и пишут"]},
{n:["Веб-камера","Веб-камера"],i:"📷",y:"1991",h:["",""],f:["Бейне түсіру және бейнеқоңырау","Съёмка видео и видеозвонки"],d:["Компьютерге қосылып, бейнеқоңырау кезінде адамның кескінін түсіреді","Подключается к компьютеру и снимает изображение человека во время видеозвонка"]},
{n:["Флеш-жад","Флеш-накопитель"],i:"💾",y:"1999–2000",h:["",""],f:["Файлдарды сақтау","Хранение файлов"],d:["USB ұяшығына қосылатын, файлдарды алып жүруге арналған шағын жад","Небольшой накопитель с USB-разъёмом для переноски файлов"]}
];
var U={
sub:["Компьютер құрылғылары әлемі","Мир компьютерных устройств"],
intro:["Компьютердің 12 сыртқы құрылғысын, олардың қызметін, тарихын және өнертапқыштарын 5 деңгейде үйрен!","Узнай о 12 периферийных устройствах компьютера, их назначении, истории и изобретателях за 5 уровней!"],
nmL:["Аты-жөнің:","Твоё имя:"],ph:["Мысалы: Аружан Серіков","Например: Аружан Серикова"],ph2:["Алдымен атыңды жаз!","Сначала введи имя!"],
start:["🚀 Ойынды бастау","🚀 Начать игру"],
lv:[["1-деңгей: Құрылғыны таны!","2-деңгей: Тарихты тап!","3-деңгей: Кім ойлап тапты?","4-деңгей: Қызметін анықта!","5-деңгей: Жылдам тест"],["Уровень 1: Узнай устройство!","Уровень 2: Найди историю!","Уровень 3: Кто изобрёл?","Уровень 4: Определи функцию!","Уровень 5: Быстрый тест"]],
ok:["✅ Дұрыс! +10 ұпай","✅ Верно! +10 очков"],bonus:["🔥 Қатарынан 3 жауап: +20 бонус!","🔥 3 подряд: бонус +20!"],
to:["⏰ Уақыт бітті! ","⏰ Время вышло! "],bad:["❌ Қате. ","❌ Неверно. "],right:["Дұрыс жауап: ","Правильный ответ: "],
nx:["Келесі ➜","Далее ➜"],nl:["Деңгейді аяқтау ➜","Завершить уровень ➜"],nr:["Нәтижені көру 🏆","Смотреть результат 🏆"],
done:[" — аяқталды! 🎉"," — пройден! 🎉"],cr:["дұрыс жауап","верных ответов"],ts:["жалпы ұпай","всего очков"],opened:["Келесі деңгей ашылды: ","Открыт следующий уровень: "],go:["Жалғастыру ➜","Продолжить ➜"],
cong:[", құттықтаймыз!",", поздравляем!"],medal:[["Алтын марапат","Қола марапат","Күміс марапат"],["Золотая награда","Бронзовая награда","Серебряная награда"]],
pts:["жинаған ұпай","набрано очков"],pc:["нәтиже","результат"],cc:["дұрыс жауап","верных"],wc:["қате жауап","ошибок"],again:["🔁 Қайта ойнау","🔁 Играть снова"]
};
function two(a,b){return a+'<span class="ru">'+b+'</span>'}
function u(k){var v=U[k];return two(v[0],v[1])}
function es(s){return String(s).replace(/&/g,"&amp;").replace(/</g,"&lt;")}
var LVN=[10,10,6,12,10];
function $(id){return document.getElementById(id)}
function shuf(a){a=a.slice();for(var i=a.length-1;i>0;i--){var j=Math.floor(Math.random()*(i+1)),t=a[i];a[i]=a[j];a[j]=t}return a}
function yr(y,l){var r=y.indexOf("–")>0;return l===0?y+(r?" жылдар":" жыл"):y+(r?" гг.":" г.")}
function qs(lv){
  if(lv===4)return shuf([0,1,2,3].reduce(function(a,l){return a.concat(qs(l))},[])).slice(0,10);
  var src=lv===1?D.filter(function(d){return d.y}):lv===2?D.filter(function(d){return d.h[0]}):D;
  function op(d){if(lv===1)return{k:d.y,s:[yr(d.y,0),yr(d.y,1)]};if(lv===2)return{k:d.h[0],s:d.h};return{k:d.n[0],s:d.n}}
  return shuf(src.map(function(d){
    var c=op(d),seen={},pool=[];
    src.forEach(function(x){var o=op(x);if(o.k!==c.k&&!seen[o.k]){seen[o.k]=1;pool.push(o)}});
    var o=shuf(shuf(pool).slice(0,3).concat([c])),n=d.n,t,e;
    if(lv===0){t=["Сипаттамаға қарап құрылғыны тап: «"+d.d[0]+"».","Найди устройство по описанию: «"+d.d[1]+"»."];e=["Бұл — "+n[0]+": "+d.f[0].toLowerCase()+".","Это — "+n[1]+": "+d.f[1].toLowerCase()+"."]}
    if(lv===1){t=[n[0]+" қай жылы (кезеңде) пайда болды?","Когда появилось устройство «"+n[1]+"»?"];e=[n[0]+" — "+c.s[0]+".",n[1]+" — "+c.s[1]+"."]}
    if(lv===2){t=[n[0]+" құрылғысын кім ойлап тапты?","Кто изобрёл устройство «"+n[1]+"»?"];e=[n[0]+" — "+d.h[0]+".",n[1]+" — "+d.h[1]+"."]}
    if(lv===3){t=["«"+d.f[0]+"» — қай құрылғының қызметі?","«"+d.f[1]+"» — функция какого устройства?"];e=[d.f[0]+" — "+n[0]+".",d.f[1]+" — "+n[1]+"."]}
    return{t:t,a:c.k,o:o,c:c,e:e};
  }));
}
var S;
function reset(){S={name:"",lv:0,qi:0,score:0,streak:0,ok:0,bad:0,res:[0,0,0,0,0],tot:[0,0,0,0,0],list:[],locked:false,tmr:null,left:15}}
reset();
var AC=null;
function beep(g){try{AC=AC||new (window.AudioContext||window.webkitAudioContext)();var o=AC.createOscillator(),x=AC.createGain();o.connect(x);x.connect(AC.destination);o.type=g?"sine":"sawtooth";var t=AC.currentTime;if(g){o.frequency.setValueAtTime(660,t);o.frequency.setValueAtTime(990,t+.1)}else{o.frequency.setValueAtTime(220,t);o.frequency.setValueAtTime(150,t+.15)}x.gain.setValueAtTime(.15,t);x.gain.exponentialRampToValueAtTime(.001,t+.35);o.start(t);o.stop(t+.35)}catch(e){}}
function show(id){["home","game","inter","end"].forEach(function(s){$(s).classList.toggle("hide",s!==id)});window.scrollTo(0,0)}
["sub","intro","nmL","start"].forEach(function(k){$(k).innerHTML=u(k)});
$("nm").placeholder=U.ph[0]+" / "+U.ph[1];
$("start").onclick=function(){
  var v=$("nm").value.trim();
  if(!v){$("nm").focus();$("nm").placeholder=U.ph2[0]+" / "+U.ph2[1];return}
  reset();S.name=v;beep(true);startLevel();
};
$("nm").onkeydown=function(e){if(e.key==="Enter")$("start").click()};
function startLevel(){
  S.list=qs(S.lv);S.qi=0;S.tot[S.lv]=S.list.length;
  $("pl").textContent="👤 "+S.name;$("tm").classList.toggle("hide",S.lv!==4);
  show("game");render();
}
function render(){
  clearInterval(S.tmr);S.locked=false;
  var q=S.list[S.qi],n=" • "+(S.qi+1)+"/"+S.list.length;
  $("lv").innerHTML=two(U.lv[0][S.lv]+n,U.lv[1][S.lv]+n);
  $("q").innerHTML=two(q.t[0],q.t[1]);
  var box=$("ans");box.innerHTML="";
  q.o.forEach(function(o){var b=document.createElement("button");b.className="opt";b.innerHTML=two(es(o.s[0]),es(o.s[1]));b.setAttribute("data-k",o.k);b.onclick=function(){answer(o,b)};box.appendChild(b)});
  $("fb").innerHTML="";$("next").classList.add("hide");$("sc").textContent=S.score;
  $("pb").style.width=(S.lv*20+S.qi/S.list.length*20)+"%";
  if(S.lv===4){S.left=15;$("tm").textContent="⏱ 15";S.tmr=setInterval(function(){S.left--;$("tm").textContent="⏱ "+S.left;if(S.left<=0){clearInterval(S.tmr);answer(null,null)}},1000)}
}
function answer(o,btn){
  if(S.locked)return;S.locked=true;clearInterval(S.tmr);
  var q=S.list[S.qi],good=!!o&&o.k===q.a,fb=$("fb");
  [].forEach.call($("ans").children,function(b){b.disabled=true;if(b.getAttribute("data-k")===q.a)b.classList.add("ok")});
  if(good){
    S.ok++;S.res[S.lv]++;S.streak++;S.score+=10;var b0=U.ok[0],b1=U.ok[1];
    if(S.streak%3===0){S.score+=20;b0+=" "+U.bonus[0];b1+=" "+U.bonus[1]}
    fb.className="fb ok";fb.innerHTML=two(b0,b1);
  }else{
    S.bad++;S.streak=0;if(btn)btn.classList.add("bad");
    var p=o===null?U.to:U.bad;
    fb.className="fb bad";fb.innerHTML=two(es(p[0]+U.right[0]+q.c.s[0]+". "+q.e[0]),es(p[1]+U.right[1]+q.c.s[1]+". "+q.e[1]));
  }
  beep(good);$("sc").textContent=S.score;
  var n=$("next");n.classList.remove("hide");n.innerHTML=u((S.qi+1<S.list.length)?"nx":(S.lv<4?"nl":"nr"));n.focus();
}
$("next").onclick=function(){
  S.qi++;
  if(S.qi<S.list.length){render();return}
  $("pb").style.width=(S.lv+1)*20+"%";
  if(S.lv<4)interlude();else finish();
};
function interlude(){
  var i=S.lv;
  $("interBox").innerHTML='<h2>'+two(U.lv[0][i]+U.done[0],U.lv[1][i]+U.done[1])+'</h2><div class="stats"><div class="stat"><b>'+S.res[i]+'/'+S.tot[i]+'</b>'+u("cr")+'</div><div class="stat"><b>'+S.score+'</b>'+u("ts")+'</div></div><p style="color:var(--mut)">'+two(U.opened[0]+'<b style="color:var(--ac)">'+U.lv[0][i+1]+'</b>',U.opened[1]+'<b style="color:var(--ac)">'+U.lv[1][i+1]+'</b>')+'</p><button class="btn big" id="go">'+u("go")+'</button>';
  show("inter");
  $("go").onclick=function(){S.lv++;startLevel()};
}
function finish(){
  var T=S.tot.reduce(function(a,b){return a+b},0),pct=Math.round(S.ok/T*100),m,i,nm=es(S.name);
  if(pct>=85){m="🥇";i=0}else if(pct>=60){m="🥈";i=2}else{m="🥉";i=1}
  var rows="";U.lv[0].forEach(function(l,k){rows+="<div><span>"+two(l,U.lv[1][k])+"</span><b>"+S.res[k]+"/"+S.tot[k]+"</b></div>"});
  $("endBox").innerHTML='<h2 style="text-align:center">'+two(nm+U.cong[0],nm+U.cong[1])+'</h2><div class="medal">'+m+'</div><h3 style="text-align:center;color:var(--gold)">'+two(U.medal[0][i],U.medal[1][i])+'</h3><div class="stats"><div class="stat"><b>'+S.score+'</b>'+u("pts")+'</div><div class="stat"><b>'+pct+'%</b>'+u("pc")+'</div><div class="stat"><b>'+S.ok+'</b>'+u("cc")+'</div><div class="stat"><b>'+S.bad+'</b>'+u("wc")+'</div></div><div class="rows">'+rows+'</div><button class="btn big" id="again">'+u("again")+'</button>';
  show("end");beep(true);
  $("again").onclick=function(){var n=S.name;reset();S.name=n;$("nm").value=n;show("home")};
}
})();
</script>
</body>
</html>
