<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Untuk Ading 💌</title>
<style>
:root{--bg:#fdf0f0;--paper:#fffaf5;--ink:#4a2c2f;--soft:#9b6b70;--accent:#c9566b;--env:#e8a9b3;--env2:#d98a98;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#1d1416;--paper:#2a1d20;--ink:#f3dfe0;--soft:#c49aa0;--accent:#ee7f93;--env:#8c4a58;--env2:#733a47}}
:root[data-theme="dark"]{--bg:#1d1416;--paper:#2a1d20;--ink:#f3dfe0;--soft:#c49aa0;--accent:#ee7f93;--env:#8c4a58;--env2:#733a47}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font-family:Georgia,"Times New Roman",serif;min-height:100vh;overflow-x:hidden}
canvas{position:fixed;inset:0;pointer-events:none;z-index:0}
#intro{position:relative;z-index:1;min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:28px;padding:24px;text-align:center;transition:opacity .8s}
#intro.gone{opacity:0;pointer-events:none;position:absolute;inset:0}
.env{width:min(300px,80vw);height:200px;position:relative;cursor:pointer;animation:float 3s ease-in-out infinite}
.env .body{position:absolute;inset:0;background:var(--env);border-radius:6px;box-shadow:0 12px 30px rgba(0,0,0,.18)}
.env .flap{position:absolute;left:0;right:0;top:0;height:110px;background:var(--env2);clip-path:polygon(0 0,100% 0,50% 100%);transform-origin:top;transition:transform .7s}
.env .seal{position:absolute;left:50%;top:92px;transform:translateX(-50%);font-size:34px;z-index:2;transition:opacity .4s}
.env.open .flap{transform:rotateX(180deg)}
.env.open .seal{opacity:0}
.env .name{position:absolute;bottom:22px;left:0;right:0;font-style:italic;color:#fff;font-size:20px}
@keyframes float{50%{transform:translateY(-8px)}}
.hint{color:var(--soft);font-style:italic}
#letter{position:relative;z-index:1;max-width:620px;margin:0 auto;padding:40px 20px 80px;display:none}
#letter.show{display:block}
.paper{background:var(--paper);border-radius:10px;padding:34px 26px;box-shadow:0 10px 40px rgba(0,0,0,.12)}
h1{font-weight:normal;font-style:italic;color:var(--accent);margin:0 0 24px;font-size:28px}
h2{font-size:13px;letter-spacing:.18em;text-transform:uppercase;color:var(--accent);margin:34px 0 10px;font-weight:normal}
p,li{line-height:1.85;font-size:17px;margin:0 0 14px}
ol{padding-left:22px;margin:0 0 14px}
.fade{opacity:0;transform:translateY(14px);transition:opacity .9s,transform .9s}
.fade.in{opacity:1;transform:none}
.sign{text-align:right;font-style:italic;color:var(--accent);font-size:20px;margin-top:30px}
.btn{display:block;margin:34px auto 0;background:var(--accent);color:#fff;border:0;border-radius:30px;padding:14px 30px;font:inherit;font-size:17px;cursor:pointer}
#reply{display:none;text-align:center;margin-top:22px;color:var(--soft);font-style:italic}
</style>
</head>
<body>
<canvas id="c"></canvas>

<section id="intro">
  <div class="env" id="env"><div class="body"></div><div class="flap"></div><div class="seal">💌</div><div class="name">Untuk Ading</div></div>
  <div class="hint">Ketuk amplopnya ya</div>
</section>

<main id="letter">
  <div class="paper">
    <h1 class="fade">Untuk Ading,</h1>

    <p class="fade">Sekeras apa pun aku marah, aku tetap sayang ke ikam. Sekeras apa pun aku kesal, itu bukan berarti aku benci. Aku justru sayang banget sama ading.</p>
    <p class="fade">Aku dari tadi nggak bisa tenang. Selalu mantau, selalu nunggu, selalu mantengin. Bahkan dari tadi aku cuma ngeliatin foto-foto kita :(</p>

    <h2 class="fade">Soal yang sebenarnya</h2>
    <p class="fade">Back to topik. Aku nggak pernah marah soal ading mau karaoke, atau soal pemahaman kita yang berbeda. Soal ading mau bebas juga aku nggak mempermasalahkan.</p>
    <p class="fade">Aku melarang karena ada beberapa hal yang aku pertimbangkan:</p>
    <ol class="fade">
      <li>Soal uang dulu. Baru kemarin karaoke, masa karaoke lagi?</li>
      <li>Soal pribadiku yang memang masih sedikit kampungan di hal ini. Aku tahu ading mau berkawan dan sebagainya, tapi kalau ke karaoke terus-menerus dalam waktu dekat, aku sendiri nggak akan mengizinkan. Selain soal keuangan, berkali-kali ke sana juga buat apa? Kalau nongkrong berkali-kali, aku sangat membebaskan.</li>
    </ol>
    <p class="fade">Ading pasti ngerti, sesuai yang aku bilang tadi juga.</p>

    <h2 class="fade">Kenapa aku diam</h2>
    <p class="fade">Sebenarnya dari awal aku cuma mau menjelaskan dan memvalidasi ading soal ini. Tapi setiap aku mau menjelaskan, ading jawab “kan aku mau” berulang kali, ditambah emosi yang nggak terkontrol sampai meledak. Makanya aku memilih memblokir.</p>
    <p class="fade">Aku merasa laki-lakinya di sini aku, yang berperan sebagai pemimpin, dan aku punya ketegasan untuk itu. Tapi setiap aku bertindak tegas, ading nggak menghiraukan. Makanya aku lebih baik diam, karena pemimpin mana yang mau terus-terusan menjelaskan ke anggotanya kalau suaranya sendiri nggak didengarkan?</p>

    <h2 class="fade">Yang aku minta</h2>
    <p class="fade">Cuma itu kok. Aku cuma minta jangan hari ini, besok, atau minggu depan kan bisa? Tolong hal-hal kayak gini diberi jarak, jangan terus-menerus. Itu hasil yang dari awal ingin aku capai waktu menegur.</p>
    <p class="fade">Kalau ditanya kenapa saat ading ingin berdamai aku nggak mau: karena di detik ading mau berdamai pun, ading memberi ancaman. Aku jadi nggak melihat ketulusan ikam. Aku nggak minta dibujuk, tapi dari ading sendiri juga nggak mau mendengarkan aku, sampai melakukan apa yang sudah aku larang. Padahal bisa loh damai, dengarkan penjelasanku, berkompromi, akur. Nggak perlu sampai sejauh ini.</p>
    <p class="fade">Sedih aja, ujungnya tetap dilakukan padahal sudah dilarang berkali-kali. Itu yang membuat aku nggak menggubris.</p>

    <h2 class="fade">Maaf dari aku</h2>
    <p class="fade">Dari aku pribadi, aku minta maaf kalau ading merasa dikekang dan sebagainya. Aku sungguh nggak bermaksud begitu. Aku cuma mau didengarkan sebagai pasangan, dan sebagai laki-laki di sini. Atas semua yang ikam rasakan selama masalah ini, aku minta maaf juga.</p>
    <p class="fade">Terakhir, tolong apa pun itu, jangan ada ego di antara aku dan ikam.</p>
    <p class="fade">Itu aja. Aku sayang ikam, selalu sayang.</p>

    <div class="sign fade">Dari aku 🤍</div>
    <button class="btn fade" id="btn">Aku sudah baca 💌</button>
    <div id="reply">Terima kasih sudah mau membaca sampai akhir.<br>Yuk kita bicara baik-baik. 🤍</div>
  </div>
</main>

<script>
const cv=document.getElementById('c'),cx=cv.getContext('2d');let W,H,P=[];
function rs(){W=cv.width=innerWidth;H=cv.height=innerHeight}rs();addEventListener('resize',rs);
const em=['💗','🌸','🤍','💕'];
function mk(){return{x:Math.random()*W,y:H+20,s:12+Math.random()*14,v:.4+Math.random()*.8,w:Math.random()*2,e:em[Math.floor(Math.random()*em.length)]}}
for(let i=0;i<14;i++){const p=mk();p.y=Math.random()*H;P.push(p)}
function loop(){cx.clearRect(0,0,W,H);P.forEach((p,i)=>{p.y-=p.v;p.w+=.02;p.x+=Math.sin(p.w)*.5;cx.globalAlpha=.45;cx.font=p.s+'px serif';cx.fillText(p.e,p.x,p.y);if(p.y<-30)P[i]=mk()});requestAnimationFrame(loop)}
loop();
function burst(){for(let i=0;i<24;i++){const p=mk();p.x=W/2+(Math.random()-.5)*120;p.y=H*.7;p.v=1.5+Math.random()*2.5;P.push(p)}setTimeout(()=>{P.length=Math.min(P.length,14)},9000)}
const env=document.getElementById('env');
env.onclick=()=>{env.classList.add('open');setTimeout(()=>{document.getElementById('intro').classList.add('gone');const l=document.getElementById('letter');l.classList.add('show');scrollTo(0,0);obs()},900)};
function obs(){const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}}),{threshold:.15});document.querySelectorAll('.fade').forEach(el=>io.observe(el))}
document.getElementById('btn').onclick=function(){burst();this.style.display='none';document.getElementById('reply').style.display='block'};
</script>
</body>
</html>
