<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>SECURE SYSTEM</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    min-height:100vh;
    overflow:hidden;
    background:#020408;
    color:#00ff88;
    font-family:Consolas,Monaco,monospace;
    display:flex;
    align-items:center;
    justify-content:center;
}

/* BACKGROUND */

canvas{
    position:fixed;
    inset:0;
    z-index:-3;
}

.overlay{
    position:fixed;
    inset:0;
    background:
    radial-gradient(circle at center,
    rgba(0,255,136,.08),
    transparent 55%);
    z-index:-2;
}

.scanlines{
    position:fixed;
    inset:0;
    pointer-events:none;
    z-index:10;
    background:repeating-linear-gradient(
        0deg,
        rgba(255,255,255,.015) 0px,
        rgba(255,255,255,.015) 1px,
        transparent 2px,
        transparent 4px
    );
}

/* CARD */

.card{
    width:92%;
    max-width:520px;
    padding:28px;
    border:1px solid rgba(0,255,136,.45);
    border-radius:22px;
    background:rgba(3,10,14,.88);
    backdrop-filter:blur(18px);
    box-shadow:
        0 0 40px rgba(0,255,136,.12),
        inset 0 0 30px rgba(0,255,136,.025);
    position:relative;
    overflow:hidden;
}

.card::before{
    content:"";
    position:absolute;
    width:150px;
    height:150px;
    background:#00ff88;
    filter:blur(100px);
    opacity:.08;
    top:-80px;
    right:-50px;
}

/* HEADER */

.header{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding-bottom:18px;
    border-bottom:1px solid rgba(255,255,255,.08);
}

.logo{
    font-size:18px;
    font-weight:bold;
    letter-spacing:2px;
}

.status{
    display:flex;
    align-items:center;
    gap:7px;
    font-size:10px;
    color:#00ff88;
}

.dot{
    width:7px;
    height:7px;
    border-radius:50%;
    background:#00ff88;
    box-shadow:0 0 12px #00ff88;
    animation:blink 1s infinite;
}

@keyframes blink{
    50%{opacity:.2}
}

/* CONTENT */

.icon{
    font-size:55px;
    text-align:center;
    margin:25px 0 10px;
    filter:drop-shadow(0 0 15px rgba(0,255,136,.4));
}

.title{
    text-align:center;
    color:white;
    font-size:25px;
    margin-bottom:8px;
}

.desc{
    text-align:center;
    color:#78908a;
    font-size:12px;
    line-height:1.6;
}

/* BUTTON */

button{
    width:100%;
    margin-top:24px;
    padding:15px;
    border:none;
    border-radius:12px;
    cursor:pointer;
    background:linear-gradient(
        135deg,
        #00ff88,
        #00c96b
    );
    color:#001b0d;
    font-family:inherit;
    font-weight:bold;
    letter-spacing:1px;
    transition:.25s;
    box-shadow:0 0 25px rgba(0,255,136,.15);
}

button:hover{
    transform:translateY(-2px);
    box-shadow:0 0 35px rgba(0,255,136,.3);
}

button:active{
    transform:scale(.97);
}

/* SCANNER */

.hidden{
    display:none!important;
}

.progress-area{
    margin-top:25px;
}

.progress-info{
    display:flex;
    justify-content:space-between;
    font-size:11px;
    color:#7b9d91;
    margin-bottom:8px;
}

.progress-bar{
    height:9px;
    border-radius:20px;
    background:#07130f;
    border:1px solid rgba(0,255,136,.2);
    overflow:hidden;
}

.progress{
    width:0%;
    height:100%;
    background:linear-gradient(
        90deg,
        #00a85a,
        #00ff88
    );
    box-shadow:0 0 15px #00ff88;
    transition:width .3s;
}

/* TERMINAL */

.terminal{
    margin-top:20px;
    height:145px;
    padding:14px;
    background:#010504;
    border:1px solid rgba(0,255,136,.15);
    border-radius:10px;
    overflow:hidden;
    font-size:10px;
    line-height:1.8;
}

.terminal div{
    opacity:.8;
}

.ok{
    color:#00ff88;
}

.warn{
    color:#ffc400;
}

/* RESULT */

.result{
    text-align:center;
}

.result-icon{
    font-size:75px;
    margin:15px 0;
    animation:bounce .8s infinite alternate;
}

@keyframes bounce{
    to{
        transform:translateY(-8px) rotate(3deg);
    }
}

.prank{
    color:#ff365e;
    font-size:42px;
    font-weight:bold;
    letter-spacing:2px;
    text-shadow:
        0 0 10px rgba(255,54,94,.7),
        0 0 30px rgba(255,54,94,.4);
    animation:glitch .8s infinite;
}

@keyframes glitch{
    0%,90%,100%{
        transform:none;
    }
    92%{
        transform:translateX(-3px);
    }
    94%{
        transform:translateX(3px);
    }
}

.safe{
    margin-top:14px;
    color:#aaa;
    font-size:13px;
    line-height:1.7;
}

.badge{
    display:inline-block;
    margin-top:18px;
    padding:8px 15px;
    border-radius:20px;
    background:rgba(0,255,136,.08);
    border:1px solid rgba(0,255,136,.25);
    color:#00ff88;
    font-size:10px;
}

/* FOOTER */

.footer{
    text-align:center;
    margin-top:20px;
    font-size:9px;
    color:#435c54;
}

/* MOBILE */

@media(max-width:400px){
    .card{
        padding:22px;
    }

    .prank{
        font-size:34px;
    }
}
</style>
</head>

<body>

<canvas id="matrix"></canvas>

<div class="overlay"></div>
<div class="scanlines"></div>

<div class="card">

    <!-- HEADER -->

    <div class="header">

        <div class="logo">
            SECURE<span style="color:white">.SYS</span>
        </div>

        <div class="status">
            <span class="dot"></span>
            SYSTEM ONLINE
        </div>

    </div>


    <!-- START -->

    <div id="start">

        <div class="icon">🛡️</div>

        <h1 class="title">
            Security Verification
        </h1>

        <p class="desc">
            Sistem akan melakukan pemeriksaan keamanan
            perangkat secara otomatis.
        </p>

        <button onclick="startScan()">
            ▶ START SECURITY SCAN
        </button>

        <div class="footer">
            SECURE SYSTEM • v4.8.1
        </div>

    </div>


    <!-- SCANNING -->

    <div id="scanning" class="hidden">

        <div class="icon">🔐</div>

        <h1 class="title">
            SYSTEM SCANNING
        </h1>

        <p class="desc">
            Please wait while the system is being checked...
        </p>

        <div class="progress-area">

            <div class="progress-info">
                <span id="scanStatus">
                    Initializing...
                </span>

                <span id="percent">
                    0%
                </span>
            </div>

            <div class="progress-bar">
                <div
                    class="progress"
                    id="progress">
                </div>
            </div>

        </div>

        <div class="terminal" id="terminal">
        </div>

    </div>


    <!-- RESULT -->

    <div id="result" class="hidden result">

        <div class="result-icon">
            😂
        </div>

        <div class="prank">
            KENA PRANK!
        </div>

        <p class="safe">

            Tenang bro 😭<br><br>

            Ini cuma simulasi tampilan.
            Tidak ada data yang diambil,
            tidak ada file yang dibaca,
            dan perangkat kamu aman.

        </p>

        <div class="badge">
            ✓ NO DATA COLLECTED
        </div>

        <button onclick="location.reload()">
            🔄 COBA LAGI
        </button>

        <div class="footer">
            Made for fun 😎
        </div>

    </div>

</div>


<script>

/* =========================
   SCANNER
========================= */

const start = document.getElementById("start");
const scanning = document.getElementById("scanning");
const result = document.getElementById("result");

const progress = document.getElementById("progress");
const percent = document.getElementById("percent");
const scanStatus = document.getElementById("scanStatus");
const terminal = document.getElementById("terminal");

const messages = [
    "Initializing security module...",
    "Checking system environment...",
    "Analyzing system files...",
    "Checking installed applications...",
    "Verifying device integrity...",
    "Running security diagnostics...",
    "Checking permissions...",
    "Finalizing security scan..."
];

const logs = [
    "Loading security engine...",
    "Module initialized successfully",
    "System environment detected",
    "Scanning local environment...",
    "Checking system configuration...",
    "Analyzing application status...",
    "No external connection required",
    "Security verification running...",
    "Finalizing diagnostic process..."
];

function startScan(){

    start.classList.add("hidden");
    scanning.classList.remove("hidden");

    let value = 0;
    let messageIndex = 0;

    const scan = setInterval(() => {

        value += Math.floor(Math.random()*7)+2;

        if(value > 100){
            value = 100;
        }

        progress.style.width = value + "%";
        percent.textContent = value + "%";

        if(messageIndex < messages.length){

            scanStatus.textContent =
                messages[messageIndex];

            messageIndex++;

        }

        addLog();

        if(value >= 100){

            clearInterval(scan);

            scanStatus.textContent =
                "Scan completed successfully";

            setTimeout(() => {

                scanning.classList.add("hidden");
                result.classList.remove("hidden");

            },1500);

        }

    },500);
}


/* TERMINAL LOG */

let logIndex = 0;

function addLog(){

    if(logIndex >= logs.length){
        logIndex = 0;
    }

    const line = document.createElement("div");

    line.className =
        Math.random() > .75 ? "warn" : "ok";

    line.textContent =
        "› " + logs[logIndex];

    terminal.appendChild(line);

    if(terminal.children.length > 7){
        terminal.removeChild(
            terminal.firstChild
        );
    }

    logIndex++;
}


/* =========================
   MATRIX BACKGROUND
========================= */

const canvas =
    document.getElementById("matrix");

const ctx =
    canvas.getContext("2d");

let width;
let height;
let columns;
let drops;

const characters =
    "01ABCDEFGHIJKLMNOPQRSTUVWXYZ#$%";

function resize(){

    width =
        canvas.width =
        window.innerWidth;

    height =
        canvas.height =
        window.innerHeight;

    columns =
        Math.floor(width / 15);

    drops =
        Array(columns).fill(1);
}

resize();

window.addEventListener(
    "resize",
    resize
);

function drawMatrix(){

    ctx.fillStyle =
        "rgba(2,4,8,.08)";

    ctx.fillRect(
        0,
        0,
        width,
        height
    );

    ctx.fillStyle =
        "#00ff88";

    ctx.font =
        "13px monospace";

    for(let i=0;i<drops.length;i++){

        const text =
            characters[
                Math.floor(
                    Math.random() *
                    characters.length
                )
            ];

        ctx.fillText(
            text,
            i*15,
            drops[i]*15
        );

        if(
            drops[i]*15 > height &&
            Math.random() > .975
        ){
            drops[i] = 0;
        }

        drops[i]++;
    }
}

setInterval(
    drawMatrix,
    50
);

</script>

</body>
</html>