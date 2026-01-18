# beleg
<!Mnkhgrl ees html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<title>❤️ Чамд зориулав</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Segoe UI',sans-serif}

/* ===== BACKGROUND IMAGE ===== */
body{
  height:100vh;
  background:
    linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.6)),
    url("https://images.unsplash.com/photo-1444703686981-a3abbc4d4fe3");
  background-size:cover;
  background-position:center;
  background-repeat:no-repeat;
  overflow:hidden;
  color:white;
}

/* ===== CENTER ===== */
.center{
  position:absolute;
  top:50%;
  left:50%;
  transform:translate(-50%,-50%);
  text-align:center;
}

/* ===== INPUT ===== */
input{
  padding:12px 18px;
  border-radius:10px;
  border:none;
  outline:none;
  font-size:18px;
}

/* ===== BUTTON ===== */
button{
  padding:12px 22px;
  border:none;
  border-radius:10px;
  background:#ff4d6d;
  color:white;
  font-size:18px;
  cursor:pointer;
}

/* ===== HINT ===== */
.hint{
  margin-top:10px;
  font-size:14px;
  opacity:.8;
}

/* ===== GIFT BOX (BIG) ===== */
#gift{
  font-size:160px; /* ТОМ БОЛГОЛОО */
  cursor:pointer;
  transition:.5s;
  display:none;
}
#gift.open{
  transform:scale(1.25) rotate(8deg);
}

/* ===== PROPOSAL ===== */
#proposal{
  font-size:52px;
  margin-top:30px;
  display:none;
  animation:fadeUp 2s ease forwards;
}
@keyframes fadeUp{
  from{opacity:0;transform:translateY(50px)}
  to{opacity:1;transform:translateY(0)}
}

/* ===== FIREWORK ===== */
.firework{
  position:absolute;
  width:8px;
  height:8px;
  background:white;
  border-radius:50%;
  animation:explode 2.5s ease-out forwards;
}
@keyframes explode{
  from{transform:scale(0)}
  to{transform:scale(50);opacity:0}
}

/* ===== LOVE TEXT ===== */
.love{
  position:absolute;
  bottom:-40px;
  font-size:22px;
  animation:rise 10s linear forwards;
}
@keyframes rise{
  to{transform:translateY(-120vh);opacity:0}
}
</style>
</head>

<body>

<div class="center">
  <div id="codeBox">
    <p style="margin-bottom:12px;">🔐 Код оруулна уу</p>
    <input id="code" placeholder="Code...">
    <br><br>
    <button onclick="checkCode()">Нээх</button>
    <div class="hint">💡 Hint: <b>Tiim</b> шүү 😉</div>
  </div>

  <div id="gift" onclick="openGift()">🎁</div>
  <div id="proposal">💍 Надтай үерхээч ❤️</div>
</div>

<script>
let opened=false;

function checkCode(){
  const code=document.getElementById("code").value;
  if(code==="Tiim"){
    document.getElementById("codeBox").style.display="none";
    document.getElementById("gift").style.display="block";
  }else{
    alert("❌ Дахиад нэг бодоод үз 😄");
  }
}

function openGift(){
  if(opened) return;
  opened=true;

  document.getElementById("gift").classList.add("open");

  fireworks();
  setTimeout(()=>{
    document.getElementById("proposal").style.display="block";
    startLove();
  },2000);
}

/* FIREWORK EFFECT */
function fireworks(){
  for(let i=0;i<10;i++){
    const f=document.createElement("div");
    f.className="firework";
    f.style.left=Math.random()*100+"%";
    f.style.top=Math.random()*70+"%";
    document.body.appendChild(f);
    setTimeout(()=>f.remove(),2500);
  }
}

/* 30 LOVE LANGUAGES */
const loves=[
"I love you","Te amo","Je t'aime","Ich liebe dich","Ti amo",
"Я тебя люблю","愛してる","사랑해","我爱你","Ik hou van jou",
"Seni seviyorum","Te iubesc","Σ'αγαπώ","Jeg elsker dig",
"Minä rakastan sinua","Mahal kita","Aku cinta kamu",
"Eu te amo","Ana behibek","Volim te","Kocham cię",
"Jag älskar dig","Te quiero","Es mīlu tevi",
"Ngiyakuthanda","Ndagukunda","Ek het jou lief",
"Ti voglio bene"
];

function startLove(){
  loves.forEach((t,i)=>{
    setTimeout(()=>{
      const d=document.createElement("div");
      d.className="love";
      d.innerText=t;
      d.style.left=Math.random()*90+"%";
      document.body.appendChild(d);
      setTimeout(()=>d.remove(),10000);
    },i*300);
  });
}
</script>

</body>
</html>
