<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>Mini Top Gear</title>

<style>
body { margin:0; overflow:hidden; background:#111; }
canvas { display:block; }

.controls {
  position: fixed;
  bottom: 20px;
  left: 20px;
}

button {
  width: 60px;
  height: 60px;
  margin: 5px;
  font-size: 20px;
  border-radius: 10px;
  border: none;
  background: #555;
  color: white;
}

.right {
  position: fixed;
  bottom: 20px;
  right: 20px;
}
</style>
</head>

<body>

<canvas id="game"></canvas>

<div class="controls">
  <button ontouchstart="keys.left=true" ontouchend="keys.left=false">⬅️</button>
  <button ontouchstart="keys.right=true" ontouchend="keys.right=false">➡️</button>
</div>

<div class="right">
  <button ontouchstart="keys.up=true" ontouchend="keys.up=false">🚀</button>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

// carro
let car = {
  x: canvas.width / 2,
  y: canvas.height - 120,
  width: 30,
  height: 50,
  speed: 0,
  maxSpeed: 8
};

// estrada
let roadX = canvas.width / 2;
let roadWidth = 200;

// inimigos
let enemies = [];

function spawnEnemy(){
  enemies.push({
    x: roadX - roadWidth/2 + Math.random()*roadWidth,
    y: -50,
    width: 30,
    height: 50,
    speed: 5
  });
}

setInterval(spawnEnemy, 1200);

let keys = {left:false,right:false,up:false};

let score = 0;

// update
function update(){

  if(keys.up){
    car.speed += 0.2;
    if(car.speed > car.maxSpeed) car.speed = car.maxSpeed;
  } else {
    car.speed *= 0.98;
  }

  if(keys.left) car.x -= 5;
  if(keys.right) car.x += 5;

  // limites da pista
  let leftLimit = roadX - roadWidth/2;
  let rightLimit = roadX + roadWidth/2 - car.width;

  if(car.x < leftLimit) car.x = leftLimit;
  if(car.x > rightLimit) car.x = rightLimit;

  // mover inimigos
  enemies.forEach(e => {
    e.y += car.speed + e.speed;
  });

  // colisão
  enemies.forEach(e => {
    if(
      car.x < e.x + e.width &&
      car.x + car.width > e.x &&
      car.y < e.y + e.height &&
      car.y + car.height > e.y
    ){
      alert("💥 Game Over!");
      location.reload();
    }
  });

  // remover inimigos fora da tela
  enemies = enemies.filter(e => e.y < canvas.height + 100);

  score += car.speed;
}

// draw
function draw(){
  ctx.clearRect(0,0,canvas.width,canvas.height);

  // estrada
  ctx.fillStyle = "#333";
  ctx.fillRect(roadX - roadWidth/2, 0, roadWidth, canvas.height);

  // linhas
  ctx.fillStyle = "white";
  for(let i=0;i<canvas.height;i+=40){
    ctx.fillRect(roadX-2, i + (Date.now()/10 % 40), 4, 20);
  }

  // carro jogador
  ctx.fillStyle = "red";
  ctx.fillRect(car.x, car.y, car.width, car.height);

  // inimigos
  ctx.fillStyle = "yellow";
  enemies.forEach(e=>{
    ctx.fillRect(e.x, e.y, e.width, e.height);
  });

  // score
  ctx.fillStyle = "white";
  ctx.fillText("Distância: " + Math.floor(score), 20, 30);
}

// loop
function loop(){
  update();
  draw();
  requestAnimationFrame(loop);
}

loop();
</script>

</body>
</html>
