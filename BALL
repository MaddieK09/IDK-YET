const ball = document.getElementById("BALL");

let x = 100;
let y = 100;
let speed = 5;
let keys = {};

document.addEventListener("keydown", e => {
    keys[e.key.toLowerCase()] = true;
});

document.addEventListener("keyup", e => {
    keys[e.key.toLowerCase()] = false;
});

function update() {
    if (keys["d"]) x += speed;
    if (keys["a"]) x -= speed;
    if (keys["w"]) y -= speed;
    if (keys["s"]) y += speed;

    ball.style.left = x + "px";
    ball.style.top = y + "px";

    requestAnimationFrame(update);
}

update();
