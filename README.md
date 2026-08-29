
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Road Runner</title>

<link rel="manifest" href="manifest.json">

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    overflow: hidden;
    background: #87ceeb;
    font-family: Arial, sans-serif;
    touch-action: none;
}

#game {
    width: 100vw;
    height: 100vh;
    position: relative;
    overflow: hidden;
    background: linear-gradient(#87ceeb 0%, #dff6ff 45%, #777 45%, #333 100%);
}

.road {
    position: absolute;
    left: 15%;
    width: 70%;
    height: 100%;
    background: #444;
}

.line {
    position: absolute;
    width: 5px;
    height: 100%;
    background: white;
    opacity: .7;
}

.line1 {
    left: 33%;
}

.line2 {
    left: 66%;
}

#player {
    position: absolute;
    bottom: 80px;
    left: 44%;
    width: 45px;
    height: 65px;
    background: #e63946;
    border-radius: 20px;
    z-index: 10;
}

.coin {
    position: absolute;
    width: 25px;
    height: 25px;
    background: gold;
    border-radius: 50%;
    border: 3px solid #d99b00;
}

.obstacle {
    position: absolute;
    width: 45px;
    height: 45px;
    background: #111;
    border-radius: 8px;
}

#score {
    position: absolute;
    top: 15px;
    left: 15px;
    z-index: 20;
    color: white;
    font-size: 24px;
    font-weight: bold;
}

#start {
    position: absolute;
    inset: 0;
    z-index: 30;
    background: rgba(0,0,0,.65);
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
}

#start button {
    padding: 15px 35px;
    font-size: 22px;
    border: none;
    border-radius: 12px;
    background: orange;
}

.controls {
    position: absolute;
    bottom: 15px;
    width: 100%;
    z-index: 20;
    text-align: center;
}

.controls button {
    width: 65px;
    height: 55px;
    margin: 5px;
    font-size: 25px;
    border: none;
    border-radius: 12px;
}
</style>
</head>

<body>

<div id="game">

    <div class="road">
        <div class="line line1"></div>
        <div class="line line2"></div>
    </div>

    <div id="score">Score: 0</div>

    <div id="player"></div>

    <div class="controls">
        <button onclick="moveLeft()">⬅️</button>
        <button onclick="jump()">⬆️</button>
        <button onclick="moveRight()">➡️</button>
    </div>

    <div id="start">
        <h1>🏃 Road Runner</h1>
        <p>Coins collect karo aur obstacles se bacho!</p>
        <button onclick="startGame()">START</button>
    </div>

</div>

<script>

let lane = 1;
let score = 0;
let playing = false;
let jumping = false;

const player = document.getElementById("player");
const game = document.getElementById("game");

function setPlayerLane() {
    const positions = ["25%", "44%", "63%"];
    player.style.left = positions[lane];
}

function moveLeft() {
    if (!playing) return;

    if (lane > 0) {
        lane--;
        setPlayerLane();
    }
}

function moveRight() {
    if (!playing) return;

    if (lane < 2) {
        lane++;
        setPlayerLane();
    }
}

function jump() {
    if (!playing || jumping) return;

    jumping = true;

    player.style.transform = "translateY(-130px)";

    setTimeout(() => {
        player.style.transform = "translateY(0)";
        jumping = false;
    }, 600);
}

function createCoin() {

    if (!playing) return;

    const coin = document.createElement("div");
    coin.className = "coin";

    const lanes = ["25%", "44%", "63%"];
    coin.style.left = lanes[Math.floor(Math.random() * 3)];
    coin.style.top = "-30px";

    game.appendChild(coin);

    let y = -30;

    const fall = setInterval(() => {

        if (!playing) {
            clearInterval(fall);
            coin.remove();
            return;
        }

        y += 6;
        coin.style.top = y + "px";

        if (y > window.innerHeight) {
            clearInterval(fall);
            coin.remove();
        }

        const p = player.getBoundingClientRect();
        const c = coin.getBoundingClientRect();

        if (
            p.left < c.right &&
            p.right > c.left &&
            p.top < c.bottom &&
            p.bottom > c.top
        ) {
            score += 10;
            document.getElementById("score").innerText =
                "Score: " + score;

            clearInterval(fall);
            coin.remove();
        }

    }, 30);
}

function createObstacle() {

    if (!playing) return;

    const obstacle = document.createElement("div");
    obstacle.className = "obstacle";

    const lanes = ["25%", "44%", "63%"];
    obstacle.style.left = lanes[Math.floor(Math.random() * 3)];
    obstacle.style.top = "-50px";

    game.appendChild(obstacle);

    let y = -50;

    const fall = setInterval(() => {

        if (!playing) {
            clearInterval(fall);
            obstacle.remove();
            return;
        }

        y += 7;
        obstacle.style.top = y + "px";

        if (y > window.innerHeight) {
            clearInterval(fall);
            obstacle.remove();
        }

        const p = player.getBoundingClientRect();
        const o = obstacle.getBoundingClientRect();

        if (
            p.left < o.right &&
            p.right > o.left &&
            p.top < o.bottom &&
            p.bottom > o.top &&
            !jumping
        ) {
            gameOver();
            clearInterval(fall);
        }

    }, 30);
}

function startGame() {

    score = 0;
    lane = 1;
    playing = true;

    document.getElementById("score").innerText =
        "Score: 0";

    document.getElementById("start").style.display =
        "none";

    setPlayerLane();

    setInterval(createCoin, 900);
    setInterval(createObstacle, 1400);
}

function gameOver() {

    playing = false;

    alert("Game Over! Your Score: " + score);

    location.reload();
}

document.addEventListener("keydown", function(e) {

    if (e.key === "ArrowLeft") moveLeft();
    if (e.key === "ArrowRight") moveRight();
    if (e.key === "ArrowUp" || e.key === " ") jump();

});

</script>

<script>
if ("serviceWorker" in navigator) {
    navigator.serviceWorker.register("service-worker.js");
}
</script>

</body>
</html>
