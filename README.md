<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Esquiva los Enemigos</title>

<style>
body{
    margin:0;
    background:#111;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    font-family:Arial,sans-serif;
}

#game{
    position:relative;
    width:500px;
    height:700px;
    background:#222;
    overflow:hidden;
    border:4px solid white;
}

#player{
    position:absolute;
    width:50px;
    height:50px;
    background:#00aaff;
    bottom:20px;
    left:225px;
    border-radius:10px;
}

.enemy{
    position:absolute;
    width:50px;
    height:50px;
    background:#ff3333;
    border-radius:10px;
}

#score{
    position:absolute;
    top:10px;
    left:10px;
    color:white;
    font-size:24px;
    z-index:10;
}

#gameOver{
    position:absolute;
    width:100%;
    height:100%;
    background:rgba(0,0,0,.85);
    color:white;
    display:none;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    z-index:100;
}

button{
    padding:10px 20px;
    font-size:18px;
    cursor:pointer;
}
</style>
</head>
<body>

<div id="game">

    <div id="score">Puntos: 0</div>

    <div id="player"></div>

    <div id="gameOver">
        <h1>GAME OVER</h1>
        <h2 id="finalScore"></h2>
        <button onclick="restart()">Jugar otra vez</button>
    </div>

</div>

<script>
const game = document.getElementById("game");
const player = document.getElementById("player");
const scoreText = document.getElementById("score");
const gameOverScreen = document.getElementById("gameOver");
const finalScore = document.getElementById("finalScore");

let playerX = 225;
let score = 0;
let gameRunning = true;
let enemySpeed = 4;

const keys = {};

document.addEventListener("keydown", e=>{
    keys[e.key] = true;
});

document.addEventListener("keyup", e=>{
    keys[e.key] = false;
});

function createEnemy(){
    if(!gameRunning) return;

    const enemy = document.createElement("div");
    enemy.classList.add("enemy");

    enemy.style.left = Math.random()*450 + "px";
    enemy.style.top = "-50px";

    game.appendChild(enemy);

    moveEnemy(enemy);
}

function moveEnemy(enemy){

    let y = -50;

    function fall(){

        if(!gameRunning){
            enemy.remove();
            return;
        }

        y += enemySpeed;
        enemy.style.top = y + "px";

        const enemyRect = enemy.getBoundingClientRect();
        const playerRect = player.getBoundingClientRect();

        if(
            enemyRect.left < playerRect.right &&
            enemyRect.right > playerRect.left &&
            enemyRect.top < playerRect.bottom &&
            enemyRect.bottom > playerRect.top
        ){
            endGame();
            return;
        }

        if(y > 700){
            score++;
            scoreText.textContent = "Puntos: " + score;

            if(score % 10 === 0){
                enemySpeed += 0.5;
            }

            enemy.remove();
            return;
        }

        requestAnimationFrame(fall);
    }

    requestAnimationFrame(fall);
}

function updatePlayer(){

    if(!gameRunning) return;

    if(keys["ArrowLeft"] || keys["a"]){
        playerX -= 7;
    }

    if(keys["ArrowRight"] || keys["d"]){
        playerX += 7;
    }

    if(playerX < 0) playerX = 0;
    if(playerX > 450) playerX = 450;

    player.style.left = playerX + "px";

    requestAnimationFrame(updatePlayer);
}

function endGame(){
    gameRunning = false;
    finalScore.textContent = "Puntuación: " + score;
    gameOverScreen.style.display = "flex";
}

function restart(){
    location.reload();
}

setInterval(()=>{
    if(gameRunning){
        createEnemy();
    }
},800);

updatePlayer();
</script>

</body>
</html>
