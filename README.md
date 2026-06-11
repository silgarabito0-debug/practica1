<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mini Juego HTML</title>
<style>
    body {
        margin: 0;
        background: #222;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        font-family: Arial, sans-serif;
        color: white;
    }

    #game {
        position: relative;
        width: 600px;
        height: 400px;
        background: #333;
        border: 3px solid white;
        overflow: hidden;
    }

    #player {
        position: absolute;
        width: 40px;
        height: 40px;
        background: dodgerblue;
        left: 280px;
        top: 180px;
    }

    .coin {
        position: absolute;
        width: 25px;
        height: 25px;
        background: crimson;
    }

    #score {
        position: absolute;
        top: 10px;
        left: 10px;
        font-size: 22px;
    }
</style>
</head>
<body>

<div id="game">
    <div id="score">Puntos: 0</div>
    <div id="player"></div>
</div>

<script>
const game = document.getElementById("game");
const player = document.getElementById("player");
const scoreText = document.getElementById("score");

let x = 280;
let y = 180;
let score = 0;
const speed = 10;

function createCoin() {
    const coin = document.createElement("div");
    coin.classList.add("coin");

    coin.style.left = Math.random() * 575 + "px";
    coin.style.top = Math.random() * 375 + "px";

    game.appendChild(coin);
}

createCoin();

document.addEventListener("keydown", (e) => {
    if (e.key === "ArrowLeft") x -= speed;
    if (e.key === "ArrowRight") x += speed;
    if (e.key === "ArrowUp") y -= speed;
    if (e.key === "ArrowDown") y += speed;

    x = Math.max(0, Math.min(560, x));
    y = Math.max(0, Math.min(360, y));

    player.style.left = x + "px";
    player.style.top = y + "px";

    checkCollision();
});

function checkCollision() {
    const coins = document.querySelectorAll(".coin");

    coins.forEach((coin) => {
        const coinRect = coin.getBoundingClientRect();
        const playerRect = player.getBoundingClientRect();

        if (
            playerRect.left < coinRect.right &&
            playerRect.right > coinRect.left &&
            playerRect.top < coinRect.bottom &&
            playerRect.bottom > coinRect.top
        ) {
            coin.remove();
            score++;
            scoreText.textContent = "Puntos: " + score;
            createCoin();
        }
    });
}
</script>

</body>
</html>S
