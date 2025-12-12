<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<title>Past Continuous vs Past Perfect – Grammar Trainer</title>
<meta name="viewport" content="width=device-width, initial-scale=1">

<style>
:root{
  --brand:#64d404;
  --bg:#f2fbf6;
  --card:#ffffff;
  --text:#1f2d1f;
  --muted:#5f6f5f;
  --border:#d9ead3;
  --ok:#2e9e44;
  --bad:#d9534f;
}
*{box-sizing:border-box}
body{
  margin:0;
  font-family:system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif;
  background:linear-gradient(135deg,#eafff2,#eef7ff);
  color:var(--text);
  padding:20px;
}
.app{
  max-width:900px;
  margin:auto;
  background:var(--card);
  border-radius:20px;
  border:1px solid var(--border);
  overflow:hidden;
}
header{
  padding:20px;
  background:linear-gradient(90deg,var(--brand),#a5ef7c);
}
.slide{display:none;padding:24px}
.slide.active{display:block}
.card{
  background:#fff;
  border-radius:16px;
  padding:20px;
  border:1px solid var(--border);
}
.box{
  border:1px solid var(--border);
  border-radius:12px;
  padding:14px;
  margin-bottom:14px;
}
.example{
  background:#f1fbee;
  border-left:4px solid var(--brand);
  padding:10px;
  border-radius:8px;
  margin-top:8px;
}
button{
  border-radius:10px;
  border:1px solid var(--border);
  background:#f6fff2;
  padding:8px 14px;
  cursor:pointer;
  font-weight:600;
}
button.primary{
  background:var(--brand);
  color:#143000;
  border:none;
}
.nav{
  display:flex;
  justify-content:space-between;
  padding:14px;
  border-top:1px solid var(--border);
}
input[type=text]{
  padding:6px 8px;
  border-radius:8px;
  border:1px solid var(--border);
}
.opt{
  padding:10px;
  border:1px solid var(--border);
  border-radius:10px;
  margin:6px 0;
  cursor:pointer;
  background:#f8fff6;
}
.correct{background:#c9f2c9}
.wrong{background:#ffd4d4}
.small{color:var(--muted);font-size:14px}
</style>
</head>

<body>
<div class="app">

<header>
  <h1>Past Continuous vs Past Perfect</h1>
  <div class="small">Spiegazione + esercizi progressivi</div>
</header>

<!-- SLIDE 1 -->
<section class="slide active">
<div class="card">
<h2>1️⃣ Past Continuous</h2>
<div class="box">
<p><b>Quando si usa:</b> per un’azione <b>in corso</b> in un momento preciso del passato.</p>
<p><b>Forma:</b> was / were + verbo + ING</p>
<div class="example">At 8 pm I <b>was studying</b>.<br>(Alle 8 stavo studiando)</div>
</div>
</div>
</section>

<!-- SLIDE 2 -->
<section class="slide">
<div class="card">
<h2>2️⃣ Past Perfect</h2>
<div class="box">
<p><b>Quando si usa:</b> per un’azione successa <b>prima</b> di un’altra azione nel passato.</p>
<p><b>Forma:</b> had + past participle</p>
<div class="example">When I arrived, they <b>had already left</b>.<br>(Quando sono arrivato, erano già andati via)</div>
</div>
</div>
</section>

<!-- SLIDE 3 -->
<section class="slide">
<div class="card">
<h2>3️⃣ Scegli il tempo corretto</h2>

<p>At 9 pm I ___ TV.</p>
<div class="opt" onclick="mark(this,true)">was watching</div>
<div class="opt" onclick="mark(this,false)">watched</div>
<div class="opt" onclick="mark(this,false)">had watched</div>

<p>By the time we arrived, the film ___</p>
<div class="opt" onclick="mark(this,false)">was starting</div>
<div class="opt" onclick="mark(this,true)">had started</div>
<div class="opt" onclick="mark(this,false)">started</div>
</div>
</section>

<!-- SLIDE 4 -->
<section class="slide">
<div class="card">
<h2>4️⃣ Ordine degli eventi</h2>

<p>When I arrived, she had finished dinner.</p>

<div class="opt" onclick="mark(this,true)">
Ha finito di cenare prima che io arrivassi
</div>
<div class="opt" onclick="mark(this,false)">
Ha finito di cenare dopo che io sono arrivato
</div>
</div>
</section>

<!-- SLIDE 5 -->
<section class="slide">
<div class="card">
<h2>5️⃣ Completa (guidato)</h2>

<p>I was ___ (study) when you called.</p>
<input type="text" data-a="studying">

<p>By the time we arrived, they had ___ (leave).</p>
<input type="text" data-a="left">

<button class="primary" onclick="checkInputs()">Check</button>
</div>
</section>

<!-- SLIDE 6 -->
<section class="slide">
<div class="card">
<h2>6️⃣ Completa (scrivibile)</h2>
<p class="small">Suggerimento: usa il verbo tra parentesi.</p>

<p>I <input type="text" data-a="was working"> (work) when the phone rang.</p>
<p>She was tired because she <input type="text" data-a="had studied"> (study) all day.</p>
<p>By the time we arrived, the meeting <input type="text" data-a="had finished"> (finish).</p>

<button class="primary" onclick="checkInputs()">Check</button>
</div>
</section>

<!-- SLIDE 7 -->
<section class="slide">
<div class="card">
<h2>7️⃣ Listening (hard)</h2>
<button class="primary" onclick="playListening()">🔊 Play</button>
<div id="listen"></div>
</div>
</section>

<!-- SLIDE 8 -->
<section class="slide">
<div class="card">
<h2>8️⃣ Speaking guidato</h2>

<p class="small">
Completa la frase e dilla ad alta voce.
</p>

<div class="example">
At 9 pm yesterday, I <b>was ________</b>.
</div>

<button onclick="speakExample()">🔊 Listen example</button>
<button class="primary" onclick="startSpeaking()">🎙️ Speak</button>

<div id="spoken" class="example">—</div>
</div>
</section>

<!-- SLIDE 9 -->
<section class="slide">
<div class="card">
<h2>9️⃣ Pronuncia</h2>

<div class="example" id="pron">
I was reading when the lights went out.
</div>

<button class="primary" onclick="playPron()">🔊 Listen</button>
</div>
</section>

<div class="nav">
<button onclick="prev()">⬅ Prev</button>
<button onclick="next()">Next ➡</button>
</div>

</div>

<script>
let i=0;
const slides=document.querySelectorAll('.slide');
function show(){slides.forEach((s,n)=>s.classList.toggle('active',n===i))}
function next(){if(i<slides.length-1){i++;show()}}
function prev(){if(i>0){i--;show()}}

function mark(el,ok){
el.classList.add(ok?'correct':'wrong');
}

function checkInputs(){
document.querySelectorAll('input[data-a]').forEach(i=>{
i.style.background=i.value.trim().toLowerCase()===i.dataset.a?'#c9f2c9':'#ffd4d4';
});
}

/* native voice */
function getVoice(){
const v=speechSynthesis.getVoices();
return v.find(x=>x.lang.startsWith('en-GB')) ||
       v.find(x=>x.lang.startsWith('en-US')) || v[0];
}

/* listening */
const listens=[
"I was working when you called.",
"I had worked when you called.",
"I worked when you called.",
"I had been working when you called."
];
let correct=0;
function playListening(){
correct=Math.floor(Math.random()*listens.length);
const u=new SpeechSynthesisUtterance(listens[correct]);
u.voice=getVoice();
speechSynthesis.speak(u);

const d=document.getElementById('listen');
d.innerHTML='';
listens.forEach((s,n)=>{
const o=document.createElement('div');
o.className='opt';
o.innerText=s;
o.onclick=()=>o.classList.add(n===correct?'correct':'wrong');
d.appendChild(o);
});
}

/* speaking */
const Rec=window.SpeechRecognition||window.webkitSpeechRecognition;
let rec=Rec?new Rec():null;
if(rec){
rec.lang='en-GB';
rec.onresult=e=>{
document.getElementById('spoken').innerText=e.results[0][0].transcript;
};
}
function startSpeaking(){if(rec)rec.start();}
function speakExample(){
const u=new SpeechSynthesisUtterance("At 9 pm yesterday, I was watching TV.");
u.voice=getVoice();
speechSynthesis.speak(u);
}

/* pronunciation */
function playPron(){
const t=document.getElementById('pron').innerText;
const u=new SpeechSynthesisUtterance(t);
u.voice=getVoice();
speechSynthesis.speak(u);
}
</script>

</body>
</html>
