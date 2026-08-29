<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport"
content="width=device-width,initial-scale=1.0,user-scalable=no">

<title>Coin Catcher</title>

<style>
*{
  box-sizing:border-box;
}

html,body{
  margin:0;
  width:100%;
  height:100%;
  overflow:hidden;
  touch-action:none;
  font-family:Arial,sans-serif;
  background:#111;
}

canvas{
  display:block;
  width:100%;
  height:100%;
}

#hud{
  position:fixed;
  top:15px;
  left:15px;
  right:15px;
  display:flex;
  justify-content:space-between;
  color:white;
  font-size:20px;
  font-weight:bold;
  text-shadow:2px 2px 4px #000;
  pointer-events:none;
}

#menu{
  position:fixed;
  inset:0;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  background:rgba(0,0,0,.75);
  color:white;
  text-align:center;
}

#menu h1{
  font-size:40px;
  margin:10px;
}

#menu button{
  border:0;
  border-radius:15px;
  padding:15px 45px;
  font-size:22px;
  font-weight:bold;
  background:#16c765;
  color:white;
}
</style>
</head>

<body>

<canvas id="game"></canvas>

<div id="hud">
  <span id="score">Score: 0</span>
  <span id="lives">❤️❤️❤️</span>
  <span id="best">Best: 0</span>
</div>

<div id="menu">
  <h1>🪙 COIN CATCHER</h1>

  <p>
    Touch the left or right side<br>
    to move the basket.
  </p>

  <button id="play">PLAY</button>
</div>

<script>

const canvas=
document.getElementById("game");

const ctx=
canvas.getContext("2d");

let W,H;

function resize(){

  W=canvas.width=
    innerWidth*devicePixelRatio;

  H=canvas.height=
    innerHeight*devicePixelRatio;

  canvas.style.width=
    innerWidth+"px";

  canvas.style.height=
    innerHeight+"px";

  ctx.setTransform(
    devicePixelRatio,
    0,
    0,
    devicePixelRatio,
    0,
    0
  );
}

resize();

addEventListener(
  "resize",
  resize
);


/* GAME */

let playing=false;

let score=0;

let lives=3;

let best=
Number(
  localStorage.getItem(
    "coinCatcherBest"
  )
)||0;

let basket;

let objects=[];

let lastTime=0;

let spawnTimer=0;

let speed=180;


/* START */

function startGame(){

  playing=true;

  score=0;

  lives=3;

  objects=[];

  speed=180;

  basket={
    x:innerWidth/2,
    y:innerHeight-80,
    width:100,
    height:35
  };

  document
  .getElementById("menu")
  .style.display="none";

  updateHUD();
}


/* SPAWN */

function spawn(){

  const coin=
    Math.random()<0.8;

  objects.push({

    x:
      25+
      Math.random()*
      (innerWidth-50),

    y:-30,

    r:18,

    type:
      coin
      ?"coin"
      :"bomb"
  });
}


/* DRAW */

function drawBackground(){

  const g=
    ctx.createLinearGradient(
      0,
      0,
      0,
      innerHeight
    );

  g.addColorStop(
    0,
    "#173d72"
  );

  g.addColorStop(
    1,
    "#07111f"
  );

  ctx.fillStyle=g;

  ctx.fillRect(
    0,
    0,
    innerWidth,
    innerHeight
  );


  /* stars */

  ctx.fillStyle=
    "rgba(255,255,255,.7)";

  for(
    let i=0;
    i<50;
    i++
  ){

    const x=
      (i*97)%innerWidth;

    const y=
      (i*53)%(
        innerHeight*.6
      );

    ctx.fillRect(
      x,
      y,
      2,
      2
    );
  }
}


/* DRAW BASKET */

function drawBasket(){

  const b=basket;

  ctx.fillStyle=
    "#d88932";

  ctx.beginPath();

  ctx.roundRect(
    b.x-b.width/2,
    b.y,
    b.width,
    b.height,
    12
  );

  ctx.fill();


  ctx.strokeStyle=
    "#f2c27b";

  ctx.lineWidth=5;

  ctx.stroke();


  ctx.strokeStyle=
    "#d88932";

  ctx.lineWidth=8;

  ctx.beginPath();

  ctx.arc(
    b.x,
    b.y+5,
    38,
    Math.PI,
    0
  );

  ctx.stroke();
}


/* DRAW COIN */

function drawCoin(o){

  ctx.fillStyle=
    "#ffd21a";

  ctx.beginPath();

  ctx.arc(
    o.x,
    o.y,
    o.r,
    0,
    Math.PI*2
  );

  ctx.fill();


  ctx.strokeStyle=
    "#fff3a0";

  ctx.lineWidth=3;

  ctx.stroke();


  ctx.fillStyle=
    "#b77900";

  ctx.font="bold 18px Arial";

  ctx.textAlign="center";

  ctx.textBaseline="middle";

  ctx.fillText(
    "$",
    o.x,
    o.y
  );
}


/* DRAW BOMB */

function drawBomb(o){

  ctx.fillStyle="#222";

  ctx.beginPath();

  ctx.arc(
    o.x,
    o.y,
    o.r,
    0,
    Math.PI*2
  );

  ctx.fill();


  ctx.strokeStyle="#777";

  ctx.lineWidth=3;

  ctx.stroke();


  ctx.strokeStyle="#ff5b35";

  ctx.lineWidth=4;

  ctx.beginPath();

  ctx.moveTo(
    o.x+8,
    o.y-15
  );

  ctx.lineTo(
    o.x+17,
    o.y-28
  );

  ctx.stroke();


  ctx.fillStyle="#ff3b20";

  ctx.beginPath();

  ctx.arc(
    o.x+18,
    o.y-30,
    5,
    0,
    Math.PI*2
  );

  ctx.fill();
}


/* COLLISION */

function hit(o){

  return(
    o.x>basket.x-basket.width/2 &&
    o.x<basket.x+basket.width/2 &&
    o.y+o.r>basket.y &&
    o.y-o.r<
      basket.y+basket.height
  );
}


/* HUD */

function updateHUD(){

  document
  .getElementById("score")
  .innerText=
    "Score: "+score;

  document
  .getElementById("lives")
  .innerText=
    "❤️".repeat(lives);

  document
  .getElementById("best")
  .innerText=
    "Best: "+best;
}


/* GAME LOOP */

function loop(time){

  requestAnimationFrame(loop);

  const delta=
    Math.min(
      (time-lastTime)/1000,
      .05
    );

  lastTime=time;


  drawBackground();


  if(!playing)
    return;


  spawnTimer+=delta;


  if(
    spawnTimer>
    Math.max(
      .3,
      .8-score/500
    )
  ){

    spawnTimer=0;

    spawn();
  }


  /* OBJECTS */

  for(
    let i=objects.length-1;
    i>=0;
    i--
  ){

    const o=objects[i];

    o.y+=
      speed*delta;

    if(hit(o)){

      if(o.type==="coin"){

        score++;

      }else{

        lives--;

      }

      objects.splice(i,1);

      updateHUD();

      if(lives<=0){

        endGame();

      }

      continue;
    }


    if(
      o.y>
      innerHeight+50
    ){

      objects.splice(i,1);
    }
  }


  speed+=
    delta*4;


  for(
    const o of objects
  ){

    if(o.type==="coin")
      drawCoin(o);
    else
      drawBomb(o);
  }


  drawBasket();

  updateHUD();
}


/* GAME OVER */

function endGame(){

  playing=false;

  if(score>best){

    best=score;

    localStorage.setItem(
      "coinCatcherBest",
      best
    );
  }


  document
  .getElementById("menu")
  .style.display="flex";

  document
  .querySelector("#menu h1")
  .innerText=
    "💥 GAME OVER";

  document
  .querySelector("#menu p")
  .innerHTML=
    "Score: "+
    score+
    "<br>Best: "+
    best;

  document
  .getElementById("play")
  .innerText=
    "PLAY AGAIN";
}


/* TOUCH */

canvas.addEventListener(
  "touchstart",
  e=>{

    if(!playing)return;

    const x=
      e.touches[0].clientX;

    basket.x=x;
  },
  {passive:false}
);


canvas.addEventListener(
  "touchmove",
  e=>{

    if(!playing)return;

    e.preventDefault();

    const x=
      e.touches[0].clientX;

    basket.x=
      Math.max(
        basket.width/2,
        Math.min(
          innerWidth-
          basket.width/2,
          x
        )
      );
  },
  {passive:false}
);


/* MOUSE */

canvas.addEventListener(
  "mousemove",
  e=>{

    if(!playing)return;

    basket.x=
      Math.max(
        basket.width/2,
        Math.min(
          innerWidth-
          basket.width/2,
          e.clientX
        )
      );
  }
);


/* PLAY */

document
.getElementById("play")
.addEventListener(
  "click",
  startGame
);


requestAnimationFrame(loop);

</script>

</body>
</html>
