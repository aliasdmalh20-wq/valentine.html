<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>Love Surprise Full Screen</title>
<style>
html, body {
  width: 100%;
  height: 100%;
  margin: 0;
  padding: 0;
  background: black;
  overflow: hidden;
  font-family: Arial, sans-serif;
}

/* مطر الحروف */
.falling{
    position:absolute;
    top:-50px;
    color:#ff4d6d;
    font-size:22px;
    font-weight:bold;
    text-shadow:0 0 10px #ff4d6d,0 0 20px #ff1e56;
    animation:fall linear forwards;
}
@keyframes fall{
    to{transform:translateY(110vh);}
}

/* القفل */
.lock-box{
    background:#ff7aa2;
    padding:40px;
    border-radius:30px;
    box-shadow:0 20px 40px rgba(0,0,0,.6);
    text-align:center;
    position:absolute;
    top:50%;
    left:50%;
    transform: translate(-50%, -50%) scale(1);
    z-index:10;
    transition:.8s;
}

.shackle{
    width:160px;
    height:100px;
    border:14px solid #fff;
    border-bottom:none;
    border-radius:80px 80px 0 0;
    position:absolute;
    top:-100px;
    left:50%;
    transform:translateX(-50%);
}

input{
    padding:12px;
    border-radius:18px;
    border:none;
    font-size:18px;
    text-align:center;
    width:140px;
}

button{
    margin-top:15px;
    padding:12px 25px;
    border:none;
    border-radius:18px;
    font-size:16px;
    font-weight:bold;
    cursor:pointer;
}

.message{
    margin-top:12px;
    color:white;
    min-height:20px;
}

/* اهتزاز */
@keyframes shake{
    0%{transform:scale(1) translateX(0);}
    25%{transform:scale(1) translateX(-5px);}
    50%{transform:scale(1) translateX(5px);}
    75%{transform:scale(1) translateX(-5px);}
    100%{transform:scale(1) translateX(0);}
}
.shake{animation:shake .4s;}

/* انفجار */
.piece{
    position:absolute;
    width:14px;
    height:14px;
    background:#ff4d6d;
    border-radius:4px;
    animation:explode 1.5s forwards;
}
@keyframes explode{
    to{
        opacity:0;
        transform:translate(var(--x),var(--y)) rotate(720deg);
    }
}

/* شاشة القلب */
.heart-screen{
    position:absolute;
    inset:0;
    display:flex;
    justify-content:center;
    align-items:center;
    opacity:0;
    transition:1.5s;
}

/* القلب */
.heart-wrapper{
    position:relative;
    width:300px;
    height:300px;
}

.heart{
    position:absolute;
    width:260px;
    height:240px;
    background:#ff2f55;
    left:20px;
    top:40px;
    transform:rotate(-45deg);
    border-radius:35px;
    box-shadow:0 0 30px #ff2f55,0 0 90px #ff2f55;
    animation:pulse 2s infinite;
}

.heart::before,
.heart::after{
    content:"";
    position:absolute;
    width:260px;
    height:240px;
    background:#ff2f55;
    border-radius:50%;
}
.heart::before{top:-130px;left:0;}
.heart::after{left:130px;top:0;}

@keyframes pulse{
    0%{transform:rotate(-45deg) scale(1);}
    50%{transform:rotate(-45deg) scale(1.05);}
    100%{transform:rotate(-45deg) scale(1);}
}

/* حرف H أخف ضوء */
.heart-letter{
    position:absolute;
    inset:0;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:120px;
    font-weight:900;
    color:white;
    z-index:5;
    text-shadow:
        0 0 8px #fff,
        0 0 20px #ff9bb5,
        0 0 40px #ff4d6d;
    pointer-events:none;
}

/* فقاعة الكلام */
.love-message{
    position:absolute;
    padding:14px 22px;
    background:rgba(255,120,160,.35);
    backdrop-filter:blur(6px);
    border-radius:26px;
    color:white;
    font-size:20px;
    font-weight:bold;
    box-shadow:0 0 20px rgba(255,120,160,.7);
    text-shadow:0 0 6px #fff,0 0 12px #ff4d6d;
    animation:float 3.5s forwards;
    max-width:80%;
}

@keyframes float{
    0%{opacity:0;transform:translateY(60px);}
    20%{opacity:1;}
    80%{opacity:1;}
    100%{opacity:0;transform:translateY(-120px);}
}
</style>
</head>

<body>

<!-- القفل -->
<div class="lock-box" id="lockBox">
    <div class="shackle"></div>
    <input type="password" id="code" maxlength="3" placeholder="Enter code">
    <br>
    <button onclick="checkCode()">Unlock</button>
    <div class="message" id="msg"></div>
</div>

<!-- القلب -->
<div class="heart-screen" id="heartScreen">
    <div class="heart-wrapper" onclick="showMessage()">
        <div class="heart"></div>
        <div class="heart-letter">H</div>
    </div>
</div>

<script>
/* مطر الحروف */
const letters="ILOVEYOU❤";
setInterval(()=>{
    const l=document.createElement("div");
    l.className="falling";
    l.style.left=Math.random()*100+"vw";
    l.style.animationDuration=4+Math.random()*3+"s";
    l.innerText=letters[Math.floor(Math.random()*letters.length)];
    document.body.appendChild(l);
    setTimeout(()=>l.remove(),7000);
},200);

/* انفجار القفل */
function explodeLock(){
    const box=document.getElementById("lockBox");
    const r=box.getBoundingClientRect();
    for(let i=0;i<50;i++){
        const p=document.createElement("div");
        p.className="piece";
        p.style.left=r.left+r.width/2+"px";
        p.style.top=r.top+r.height/2+"px";
        p.style.setProperty('--x',(Math.random()*400-200)+"px");
        p.style.setProperty('--y',(Math.random()*400-200)+"px");
        document.body.appendChild(p);
        setTimeout(()=>p.remove(),1500);
    }
}

/* تحقق الكود */
function checkCode(){
    const value=document.getElementById("code").value;
    const box=document.getElementById("lockBox");
    if(value==="564"){
        explodeLock();
        box.style.opacity="0";
        setTimeout(()=>box.style.display="none",800);
        setTimeout(()=>document.getElementById("heartScreen").style.opacity="1",1500);
    }else{
        document.getElementById("msg").innerText="كود غلط ❤️";
        box.classList.add("shake");
        setTimeout(()=>box.classList.remove("shake"),400);
    }
}

/* الجمل */
const messages=[
"بحبك يا أجمل نعمة في حياتي 💘",
"إنتِ أغلى حاجة حصلتلي في الدنيا ❤️",
"معاكِ بحس إن الحياة ليها طعم تاني 💖",
"وجودك في حياتي أكبر دليل إن ربنا بيحبني 💞",
"وبس كده 😘"
];
let index=0;

function showMessage(){
    const m=document.createElement("div");
    m.className="love-message";
    m.innerText=messages[index];
    m.style.left="50%";
    m.style.top="50%";
    m.style.transform=`translate(${Math.random()*160-80}px,${Math.random()*100-50}px)`;
    document.body.appendChild(m);
    setTimeout(()=>m.remove(),3500);
    index=(index+1)%messages.length;
}
</script>

</body>
</html>
