<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>نقطه گیر </title>
<style>
body {
    margin: 0;
    font-family: sans-serif;
    display: flex;
    justify-content: center;
    background: #0b1220;
    color: white;
}
.container {
    width: 360px;
    margin-top: 20px;
    text-align: center; /* دکمه وسط */
}
.header {
    background: #111827;
    border-radius: 18px;
    padding: 12px;
}
.info {
    display: flex;
    justify-content: space-between;
    margin-top: 8px;
    font-size: 13px;
    padding: 0 10px;
}
.game-box {
    margin-top: 12px;
    height: 420px;
    background: #1e293b;
    border-radius: 20px;
    position: relative;
    overflow: hidden;
}
.dot {
    width: 50px;
    height: 50px;
    border-radius: 50%;
    position: absolute;
    background: conic-gradient(#22d3ee, #a855f7, #ec4899, #22d3ee);
    cursor: pointer;
    transition: transform 0.2s, opacity 0.3s, box-shadow 0.2s;
}
button {
    width: 140px;
    margin-top: 12px;
    padding: 8px;
    border: none;
    border-radius: 12px;
    font-size: 14px;
    color: white;
    cursor: pointer;
    background: #06b6d4;
}
button:disabled { background: #334155; }
</style>
</head>
<body>

<div class="container">
    <div class="header">
        <h2>🎯 نقطه گیر</h2>
        <div class="info">
            <div>⏱ <span id="time">30</span>s</div>
            <div>⭐ <span id="score">0</span></div>
        </div>
    </div>

    <div class="game-box" id="gameBox"></div>

    <button id="startBtn">▶ شروع بازی</button>
</div>

<audio id="clickSound">
    <source src="https://freesound.org/data/previews/66/66717_931655-lq.mp3" type="audio/mpeg">
</audio>

<script>
let score = 0;
let time = 30;
let playing = false;
let timer = null;

const box = document.getElementById("gameBox");
const scoreEl = document.getElementById("score");
const timeEl = document.getElementById("time");
const startBtn = document.getElementById("startBtn");
const clickSound = document.getElementById("clickSound");

let dot = null;

function spawnDot() {
    if (!playing) return;
    if(dot) box.removeChild(dot);
    dot = document.createElement("div");
    dot.className = "dot";
    dot.style.left = Math.random() * (box.clientWidth - 50) + "px";
    dot.style.top = Math.random() * (box.clientHeight - 50) + "px";
    dot.onclick = () => hitDot(dot);
    box.appendChild(dot);
}

function hitDot(dot) {
    if(!playing) return;
    score++;
    scoreEl.textContent = score;
    clickSound.currentTime = 0;
    clickSound.play();
    // افکت ضربه: بزرگ شدن و سایه
    dot.style.transform = "scale(1.8)";
    dot.style.boxShadow = "0 0 20px #ff49db";
    dot.style.opacity = 0;
    setTimeout(spawnDot, 200);
}

function startGame() {
    if (playing) return;
    score = 0;
    time = 30;
    playing = true;
    scoreEl.textContent = score;
    timeEl.textContent = time;
    startBtn.disabled = true;
    spawnDot();
    clearInterval(timer);
    timer = setInterval(() => {
        time--;
        timeEl.textContent = time;
        if(time <= 0) endGame();
    }, 1000);
}

function endGame() {
    playing = false;
    if(dot) box.removeChild(dot);
    startBtn.disabled = false;
    alert("⏰ بازی تمام شد!\nامتیاز شما: " + score);
}

startBtn.addEventListener("click", startGame);
</script>

</body>
</html>
