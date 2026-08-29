<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Coin Catcher</title>

<style>
body{
    margin:0;
    overflow:hidden;
    background:#87ceeb;
    font-family:Arial;
}

canvas{
    display:block;
}

#score{
    position:fixed;
    top:15px;
    left:15px;
    color:white;
    font-size:24px;
    font-weight:bold;
    z-index:5;
}

#basket{
    position:fixed;
    bottom:40px;
    left:50%;
    transform:translateX(-50%);
    width:120px;
    height:45px;
    background:#9b5a24;
    border:6px solid #e0a15b;
    border-radius:0 0 30px 30px;
    z-index:5;
}

#basket::before{
    content:"";
    position:absolute;
    width:70px;
    height:35px;
    border:6px solid #9b5a24;
    border-bottom:0;
    border-radius:50px 50px 0 0;
    left:19px;
    top:-35px;
}
</style>
</head>

<body>

<div id="score">🪙 Score: 0</div>
<div id="basket"></div>

<canvas id="game"></canvas>

<script>

const canvas =
document.getElementById("game");

const ctx =
canvas.getContext("2d");

let score = 0;

let coin = {
    x: Math.random()*innerWidth,
    y: -30,
    speed: 4
};

function resize(){

    canvas.width =
        innerWidth;

    canvas.height =
        innerHeight;
}

resize();

window.addEventListener(
    "resize",
    resize
);


function drawCoin(){

    ctx.beginPath();

    ctx.arc(
        coin.x,
        coin.y,
        18,
        0,
        Math.PI*2
    );

    ctx.fillStyle =
        "#FFD700";

    ctx.fill();

    ctx.strokeStyle =
        "#fff2a8";

    ctx.lineWidth = 4;

    ctx.stroke();

    ctx.fillStyle =
        "#9b7000";

    ctx.font =
        "bold 18px Arial";

    ctx.textAlign =
        "center";

    ctx.textBaseline =
        "middle";

    ctx.fillText(
        "$",
        coin.x,
        coin.y
    );
}


function newCoin(){

    coin.x =
        25 +
        Math.random()*
        (innerWidth-50);

    coin.y = -30;

    coin.speed += .1;
}


function game(){

    ctx.clearRect(
        0,
        0,
        innerWidth,
        innerHeight
    );

    coin.y +=
        coin.speed;


    const basket =
        document.getElementById(
            "basket"
        );

    const rect =
        basket.getBoundingClientRect();


    if(
        coin.y+18 >= rect.top &&
        coin.x >= rect.left &&
        coin.x <= rect.right
    ){

        score++;

        document
        .getElementById("score")
        .innerText =
            "🪙 Score: " + score;

        newCoin();
    }


    if(
        coin.y >
        innerHeight+30
    ){

        newCoin();
    }


    drawCoin();

    requestAnimationFrame(
        game
    );
}


/* MOBILE TOUCH */

document.addEventListener(
    "touchmove",
    function(e){

        const x =
            e.touches[0].clientX;

        const basket =
            document.getElementById(
                "basket"
            );

        basket.style.left =
            x + "px";
    },
    {passive:true}
);


/* MOUSE */

document.addEventListener(
    "mousemove",
    function(e){

        const basket =
            document.getElementById(
                "basket"
            );

        basket.style.left =
            e.clientX + "px";
    }
);


game();

</script>

</body>
</html>
