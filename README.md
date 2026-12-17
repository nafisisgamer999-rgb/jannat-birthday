<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#ff9aaf">
<title>Happy Birthday Jannat ❤️</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    min-height: 100vh;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #ff9a9e, #fad0c4, #fbc2eb);
    display: flex;
    justify-content: center;
    align-items: center;
    overflow-x: hidden;
    color: white;
    padding: 20px 0;
}

.card {
    width: 90%;
    max-width: 600px;
    min-height: 500px;
    padding: 35px 25px;
    margin: auto;
    text-align: center;
    background: rgba(255,255,255,0.2);
    backdrop-filter: blur(15px);
    -webkit-backdrop-filter: blur(15px);
    border: 1px solid rgba(255,255,255,0.4);
    border-radius: 25px;
    box-shadow: 0 10px 40px rgba(0,0,0,0.15);
    position: relative;
    z-index: 2;
}

.step {
    display: none;
    animation: fadeIn 0.8s ease;
}

.step.active {
    display: block;
}

h1 {
    font-size: 2.2rem;
    margin: 20px 0;
    color: white;
    text-shadow: 2px 3px 8px rgba(0,0,0,0.2);
}

h2 {
    font-size: 1.7rem;
    margin: 20px 0;
}

p {
    font-size: 1.05rem;
    line-height: 1.8;
    margin: 15px 0;
}

button {
    border: none;
    padding: 13px 25px;
    margin-top: 20px;
    border-radius: 30px;
    background: #ff4f81;
    color: white;
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    box-shadow: 0 5px 15px rgba(0,0,0,0.15);
    transition: 0.3s;
    -webkit-tap-highlight-color: transparent;
}

button:hover {
    transform: scale(1.07);
    background: #ff2867;
}

button:focus-visible {
    outline: 3px solid white;
    outline-offset: 4px;
}

.small {
    font-size: 0.9rem;
    opacity: 0.9;
}

#heartGame {
    position: relative;
    width: 100%;
    height: 220px;
    margin-top: 20px;
    border-radius: 20px;
    background: rgba(255,255,255,0.18);
    overflow: hidden;
}

#catchHeart {
    position: absolute;
    font-size: 40px;
    cursor: pointer;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
    transition: left 0.2s, top 0.2s;
    border: none;
    background: transparent;
    padding: 0;
    margin: 0;
    box-shadow: none;
    line-height: 1;
}

#catchHeart:hover {
    background: transparent;
    transform: scale(1.15);
}

.gift {
    font-size: 100px;
    cursor: pointer;
    display: inline-block;
    transition: 0.5s;
    margin: 25px;
    user-select: none;
    -webkit-tap-highlight-color: transparent;
}

.gift.open {
    transform: rotate(15deg) scale(1.3);
}

.hidden {
    display: none !important;
}

.cake {
    font-size: 100px;
    margin: 20px;
}

#flame {
    display: inline-block;
    cursor: pointer;
    font-size: 35px;
    animation: flicker 0.5s infinite alternate;
    user-select: none;
}

.final-message {
    text-align: left;
    font-size: 1rem;
    line-height: 1.9;
}

.final-message p {
    margin-bottom: 15px;
}

.balloon {
    position: fixed;
    bottom: -100px;
    font-size: 35px;
    animation: floatUp 12s linear forwards;
    z-index: 1;
    pointer-events: none;
}

.heart {
    position: fixed;
    bottom: -50px;
    font-size: 20px;
    animation: floatUp 9s linear forwards;
    z-index: 1;
    pointer-events: none;
}

.sparkle {
    position: fixed;
    font-size: 15px;
    animation: sparkle 2s infinite;
    pointer-events: none;
    z-index: 1;
}

.confetti {
    position: fixed;
    top: -30px;
    pointer-events: none;
    z-index: 10;
    animation: confettiFall 4s linear forwards;
}

@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@keyframes floatUp {
    0% {
        transform: translateY(0) rotate(0);
        opacity: 0;
    }
    10% {
        opacity: 1;
    }
    100% {
        transform: translateY(-120vh) rotate(360deg);
        opacity: 0;
    }
}

@keyframes flicker {
    from {
        transform: scale(1);
    }
    to {
        transform: scale(1.2);
    }
}

@keyframes sparkle {
    0%, 100% {
        opacity: 0.2;
        transform: scale(0.7);
    }
    50% {
        opacity: 1;
        transform: scale(1.3);
    }
}

@keyframes confettiFall {
    0% {
        transform: translateY(0) rotate(0);
        opacity: 1;
    }
    100% {
        transform: translateY(110vh) rotate(720deg);
        opacity: 0;
    }
}

@media(max-width: 480px) {
    h1 {
        font-size: 1.8rem;
    }

    h2 {
        font-size: 1.4rem;
    }

    .card {
        padding: 25px 18px;
    }

    .final-message {
        font-size: 0.95rem;
    }
}

@media(prefers-reduced-motion: reduce) {
    *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        scroll-behavior: auto !important;
    }
}
</style>
</head>

<body>

<div class="card">

    <!-- STEP 1 -->
    <section class="step active" id="step0">

        <p class="small">A LITTLE SURPRISE FOR YOU</p>

        <h1>Hey Jannat! ❤️</h1>

        <p>
            Today is not just another day.
            It's the day my favorite person named Jannat
            came into this world.
        </p>

        <p>Are you ready for your little surprise? 🥺</p>

        <button onclick="nextStep()">
            Open Your Surprise 💝
        </button>

    </section>


    <!-- STEP 2 -->
    <section class="step" id="step1">

        <h1>First, catch my heart ❤️</h1>

        <p>
            Before you get your birthday surprise,
            I have a little challenge for you!
        </p>

        <p>Catch 5 hearts to continue!</p>

        <h2>
            Hearts caught:
            <span id="score">0</span>/5
        </h2>

        <div id="heartGame">
            <button id="catchHeart"
                    type="button"
                    aria-label="Catch the heart">
                ❤️
            </button>
        </div>

    </section>


    <!-- STEP 3 -->
    <section class="step" id="step2">

        <h1>A Little Gift For You 🎁</h1>

        <p>Tap the gift box gently.</p>

        <div class="gift"
             id="giftBox"
             role="button"
             tabindex="0"
             aria-label="Open gift"
             onclick="openGift()"
             onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();openGift();}">
            🎁
        </div>

        <p id="giftMessage" class="hidden">
            Inside this gift is my love, my prayers,
            and a whole lot of happiness for you.
            Because you deserve all the beautiful things
            in this world. 🥺❤️
        </p>

        <button id="giftNext"
                class="hidden"
                onclick="nextStep()">
            Continue ✨
        </button>

    </section>


    <!-- STEP 4 -->
    <section class="step" id="step3">

        <h1>Make A Wish, Jannat! 🕯️</h1>

        <div class="cake">
            🎂
            <div id="flame"
                 role="button"
                 tabindex="0"
                 aria-label="Blow out candle"
                 onclick="blowCandle()"
                 onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();blowCandle();}">
                🔥
            </div>
        </div>

        <p>
            Close your eyes, make a beautiful wish,
            and get ready to welcome another wonderful
            year of your life.
        </p>

        <p>Click the candle flame to blow it out. ✨</p>

    </section>


    <!-- STEP 5 -->
    <section class="step" id="step4">

        <h1>Happy Birthday Jannat! ❤️</h1>

        <div class="final-message">

            <p>
                On your special day, I just want to say that
                you are one of the most beautiful blessings
                in my life. Your smile makes my world softer,
                your presence makes my heart peaceful,
                and your love makes every day feel special.
            </p>

            <p>
                May Allah bless you with endless happiness,
                good health, success, and peace.
                May every dream in your heart come true.
                I'm genuinely lucky to have you as a sister. ❤️
            </p>

            <p>
                It's amazing how two strangers can meet online
                and build such a lovely sibling bond.
                Even though we haven't met in person,
                I'm truly happy our paths crossed.
            </p>

            <p>
                You're just two days younger than me,
                so don't forget to give your two-days-older
                brother some respect! 😂❤️
            </p>

            <p>
                Keep smiling, keep shining, and never stop
                being the wonderful Jannat you are.
                No matter how far apart we are,
                I hope our bond always stays beautiful.
            </p>

            <p>
                Happy Birthday once again, Jannat! 🥹💗
            </p>

            <p>
                With lots of love,<br>
                <b>Your two-days-older brother! 🫶🏻</b>
            </p>

        </div>

        <button onclick="restartWish()">
            Replay Surprise 💖
        </button>

    </section>

</div>


<script>
"use strict";

let currentStep = 0;
let score = 0;
let giftOpened = false;
let candleBlown = false;

let heartTimer;
let giftTimer;
let candleTimer;

const steps = document.querySelectorAll(".step");
const catchHeart = document.getElementById("catchHeart");
const heartGame = document.getElementById("heartGame");
const scoreEl = document.getElementById("score");


/* SHOW PAGE */

function showStep(index) {

    clearTimeout(heartTimer);
    clearTimeout(giftTimer);
    clearTimeout(candleTimer);

    steps.forEach(step => {
        step.classList.remove("active");
    });

    currentStep = index;
    steps[index].classList.add("active");

    if (index === 1) {
        catchHeart.style.display = "block";
        moveHeart();
    }

    if (index === 4) {
        launchConfetti(120);
    }

}


/* NEXT PAGE */

function nextStep() {

    if (currentStep < 4) {
        showStep(currentStep + 1);
    }

}


/* HEART GAME */

function moveHeart() {

    const maxX = Math.max(0, heartGame.clientWidth - 50);
    const maxY = Math.max(0, heartGame.clientHeight - 50);

    const randomX = Math.random() * maxX;
    const randomY = Math.random() * maxY;

    catchHeart.style.left = randomX + "px";
    catchHeart.style.top = randomY + "px";

}


catchHeart.addEventListener("click", function() {

    if (currentStep !== 1 || score >= 5) return;

    score++;

    scoreEl.textContent = score;

    if (score >= 5) {

        catchHeart.style.display = "none";

        heartTimer = setTimeout(() => {
            showStep(2);
        }, 700);

    } else {

        moveHeart();

    }

});


/* OPEN GIFT */

function openGift() {

    if (giftOpened) return;

    giftOpened = true;

    const box = document.getElementById("giftBox");

    box.classList.add("open");
    box.textContent = "💝";

    document.getElementById("giftMessage")
        .classList.remove("hidden");

    giftTimer = setTimeout(() => {

        document.getElementById("giftNext")
            .classList.remove("hidden");

    }, 1200);

}


/* BLOW CANDLE */

function blowCandle() {

    if (candleBlown) return;

    candleBlown = true;

    document.getElementById("flame").style.display = "none";

    launchConfetti(120);

    candleTimer = setTimeout(() => {
        showStep(4);
    }, 1500);

}


/* CONFETTI */

function launchConfetti(amount = 100) {

    const symbols = ["🎉", "✨", "💖", "💕", "🌸"];

    for (let i = 0; i < amount; i++) {

        const item = document.createElement("div");

        item.className = "confetti";

        item.textContent =
            symbols[Math.floor(Math.random() * symbols.length)];

        item.style.left = Math.random() * 100 + "vw";

        item.style.fontSize =
            (15 + Math.random() * 20) + "px";

        item.style.animationDuration =
            (3 + Math.random() * 3) + "s";

        document.body.appendChild(item);

        setTimeout(() => {
            item.remove();
        }, 7000);

    }

}


/* FLOATING HEARTS */

function createFloatingHearts() {

    setInterval(() => {

        const heart = document.createElement("div");

        heart.className = "heart";

        heart.textContent =
            ["❤️", "💗", "💕", "💖"][
                Math.floor(Math.random() * 4)
            ];

        heart.style.left = Math.random() * 100 + "vw";

        heart.style.animationDuration =
            (7 + Math.random() * 5) + "s";

        document.body.appendChild(heart);

        setTimeout(() => {
            heart.remove();
        }, 12000);

    }, 1000);

}


/* FLOATING BALLOONS */

function createBalloons() {

    setInterval(() => {

        const balloon = document.createElement("div");

        balloon.className = "balloon";

        balloon.textContent =
            ["🎈", "🎈", "💗"][
                Math.floor(Math.random() * 3)
            ];

        balloon.style.left = Math.random() * 100 + "vw";

        balloon.style.animationDuration =
            (9 + Math.random() * 5) + "s";

        document.body.appendChild(balloon);

        setTimeout(() => {
            balloon.remove();
        }, 14000);

    }, 1800);

}


/* SPARKLES */

function createSparkles() {

    setInterval(() => {

        const sparkle = document.createElement("div");

        sparkle.className = "sparkle";
        sparkle.textContent = "✨";

        sparkle.style.left = Math.random() * 100 + "vw";
        sparkle.style.top = Math.random() * 100 + "vh";

        document.body.appendChild(sparkle);

        setTimeout(() => {
            sparkle.remove();
        }, 2000);

    }, 500);

}


/* REPLAY EVERYTHING */

function restartWish() {

    score = 0;
    giftOpened = false;
    candleBlown = false;

    scoreEl.textContent = "0";

    catchHeart.style.display = "block";

    document.getElementById("giftBox")
        .classList.remove("open");

    document.getElementById("giftBox").textContent = "🎁";

    document.getElementById("giftMessage")
        .classList.add("hidden");

    document.getElementById("giftNext")
        .classList.add("hidden");

    document.getElementById("flame").style.display =
        "inline-block";

    showStep(0);

}


/* START ANIMATIONS */

createFloatingHearts();
createBalloons();
createSparkles();

</script>

</body>
</html>
