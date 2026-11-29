# Veeru-
ntg

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Veeru 💗</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Pacifico&family=Playfair+Display:wght@500;600;700&display=swap');

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'DM Sans', sans-serif;
    background: #100e20;
    color: white;
    overflow-x: hidden;
}

html {
    scroll-behavior: smooth;
}

section {
    min-height: 100vh;
    padding: 80px 20px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
}

h1, h2 {
    font-family: 'Playfair Display', serif;
}

.script {
    font-family: 'Pacifico', cursive;
    color: #ffb9d0;
}

button {
    border: none;
    cursor: pointer;
    font-family: inherit;
    transition: .3s;
}

button:hover {
    transform: scale(1.06);
}

/* Background */

.stars {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: -1;
    background:
      radial-gradient(circle at 15% 20%, #574477 0, transparent 30%),
      radial-gradient(circle at 85% 75%, #743f71 0, transparent 30%),
      linear-gradient(135deg, #100e20, #211733, #17132a);
}

.heart {
    position: fixed;
    bottom: -30px;
    font-size: 20px;
    opacity: .5;
    animation: floatUp 9s linear infinite;
    pointer-events: none;
    z-index: 5;
}

@keyframes floatUp {
    to {
        transform: translateY(-110vh) rotate(360deg);
        opacity: 0;
    }
}

/* Welcome */

#welcome {
    background: linear-gradient(145deg, #21152f, #17152c);
}

.tag {
    color: #ffc3d8;
    letter-spacing: 4px;
    font-size: 12px;
    margin-bottom: 25px;
}

#welcome h1 {
    font-size: clamp(45px, 9vw, 85px);
    line-height: 1.15;
    margin-bottom: 20px;
}

#welcome p {
    color: #d8c8df;
    font-size: 17px;
    max-width: 550px;
    line-height: 1.8;
    margin-bottom: 35px;
}

.main-btn {
    padding: 16px 35px;
    border-radius: 40px;
    color: #302039;
    background: linear-gradient(90deg, #ffc1d6, #d7baff);
    font-weight: 700;
    box-shadow: 0 0 30px #e5a8d766;
}

/* Birthday */

#birthday {
    background: linear-gradient(140deg, #352344, #17142c);
}

.big-cake {
    font-size: 100px;
    margin: 30px;
    animation: bounce 2s infinite;
}

@keyframes bounce {
    50% { transform: translateY(-15px); }
}

#birthday h1 {
    font-size: clamp(40px, 8vw, 75px);
    color: #ffc5db;
}

#birthday p {
    color: #e6d7eb;
    margin-top: 20px;
    line-height: 1.8;
}

/* Friendship */

#friendship {
    background: #21172f;
}

.section-title {
    font-size: clamp(35px, 6vw, 55px);
    margin-bottom: 20px;
    color: #ffc1d8;
}

.subtitle {
    max-width: 600px;
    line-height: 1.8;
    color: #d9c9df;
    margin-bottom: 40px;
}

.memory-card {
    max-width: 650px;
    width: 100%;
    padding: 35px;
    border: 1px solid #ffffff22;
    border-radius: 25px;
    background: #ffffff0c;
    backdrop-filter: blur(10px);
    line-height: 2;
    color: #f4e7f2;
}

/* Reasons */

#reasons {
    background: linear-gradient(135deg, #21182e, #33203b);
}

.reasons-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 18px;
    max-width: 750px;
    width: 100%;
}

.reason {
    padding: 28px 15px;
    background: #ffffff10;
    border: 1px solid #ffffff22;
    border-radius: 20px;
    transition: .3s;
}

.reason:hover {
    transform: translateY(-8px);
    background: #ffffff20;
}

.reason span {
    font-size: 35px;
}

.reason h3 {
    color: #ffc5da;
    margin: 15px 0 8px;
}

.reason p {
    color: #d7c8df;
    font-size: 14px;
    line-height: 1.7;
}

/* Funny section */

#fun {
    background: #181629;
}

#fun button {
    padding: 15px 25px;
    margin: 10px;
    border-radius: 30px;
    background: #f7bad5;
    color: #25192f;
    font-weight: bold;
}

#funny-message {
    margin-top: 30px;
    font-size: 20px;
    color: #ffc5dc;
    max-width: 500px;
}

/* Letter */

#letter {
    background: linear-gradient(145deg, #35213c, #17152b);
}

.letter-paper {
    max-width: 650px;
    padding: 40px 30px;
    background: #f9e9ef;
    color: #493143;
    border-radius: 8px;
    line-height: 2;
    text-align: left;
    box-shadow: 0 20px 60px #0005;
    transform: rotate(-1deg);
}

.letter-paper h2 {
    color: #9b557e;
    margin-bottom: 20px;
}

/* Cake */

#cake-section {
    background: #21172f;
}

.cake {
    font-size: 120px;
    margin: 30px;
    cursor: pointer;
    transition: .3s;
}

.cake:hover {
    transform: scale(1.1);
}

#cake-message {
    color: #ffc1d8;
    margin: 20px;
    min-height: 35px;
}

/* Final */

#final {
    background: radial-gradient(circle, #49305a, #100e20);
}

#final h1 {
    font-size: clamp(38px, 7vw, 70px);
    color: #ffc1d8;
    margin: 20px;
}

.secret {
    display: none;
    max-width: 550px;
    margin: 25px auto;
    padding: 30px;
    border-radius: 20px;
    background: #ffffff12;
    line-height: 2;
    color: #f4dceb;
}

footer {
    padding: 25px;
    text-align: center;
    color: #bda8c9;
    background: #100e20;
}

/* Confetti */

.confetti {
    position: fixed;
    width: 9px;
    height: 12px;
    top: -20px;
    z-index: 10;
    animation: fall 4s linear forwards;
    pointer-events: none;
}

@keyframes fall {
    to {
        transform: translateY(110vh) rotate(720deg);
        opacity: 0;
    }
}

@media(max-width:600px) {
    .reasons-grid {
        grid-template-columns: 1fr;
    }

    .letter-paper {
        padding: 25px 20px;
    }
}
</style>
</head>

<body>

<div class="stars"></div>

<!-- WELCOME -->

<section id="welcome">
    <div class="tag">A LITTLE SURPRISE FOR SOMEONE SPECIAL</div>

    <h1>Hey, <span class="script">Veeru!</span> 💗</h1>

    <p>
        Sooo... someone has a birthday!
        And I couldn't let this day pass without
        making something special for you.
    </p>

    <button class="main-btn" onclick="startSurprise()">
        Open Your Surprise ✨
    </button>

    <p style="margin-top:30px;font-size:13px;">
        Made with friendship, love and a little madness.
    </p>
</section>

<!-- BIRTHDAY -->

<section id="birthday">
    <div class="big-cake">🎂</div>

    <h1>Happy Birthday!</h1>

    <h2 class="script" style="font-size:40px;">
        Dear Veeru 💕
    </h2>

    <p>
        Today is all about you!<br>
        More smiles, more happiness and endless reasons to celebrate.
    </p>

    <button class="main-btn" style="margin-top:30px;"
      onclick="document.getElementById('friendship').scrollIntoView()">
        Let's take a little journey ↓
    </button>
</section>

<!-- FRIENDSHIP -->

<section id="friendship">
    <h2 class="section-title">Two Years of Us 🌙</h2>

    <p class="subtitle">
        Who knew an online conversation could turn into
        a friendship worth celebrating?
    </p>

    <div class="memory-card">
        <h2 class="script" style="font-size:30px;">
            From strangers to besties 💌
        </h2>

        Two years of knowing each other.<br>
        Two years of random conversations.<br>
        Two years of laughter, silly talks and memories.<br><br>

        Even though we haven't met in person,
        I'm genuinely glad our paths crossed.<br><br>

        Distance doesn't make a friendship less special.
        And ours is proof of that. 💗
    </div>
</section>

<!-- REASONS -->

<section id="reasons">
    <h2 class="section-title">Why You're Awesome 🫶</h2>

    <p class="subtitle">
        A few little reminders of how special you are.
    </p>

    <div class="reasons-grid">

        <div class="reason">
            <span>😂</span>
            <h3>Your Humor</h3>
            <p>You make ordinary conversations fun.</p>
        </div>

        <div class="reason">
            <span>💗</span>
            <h3>Your Friendship</h3>
            <p>I'm glad I found a friend like you.</p>
        </div>

        <div class="reason">
            <span>🌻</span>
            <h3>Your Presence</h3>
            <p>Even a random chat can make a day better.</p>
        </div>

        <div class="reason">
            <span>✨</span>
            <h3>Just You</h3>
            <p>Never stop being your wonderful self.</p>
        </div>

    </div>
</section>

<!-- FUN -->

<section id="fun">
    <h2 class="section-title">A Tiny Bestie Test 😂</h2>

    <p class="subtitle">
        Let's see what kind of birthday boy you are!
    </p>

    <h3>Choose your birthday mood:</h3>

    <div style="margin-top:25px;">
        <button onclick="funny('Certified birthday king! 👑')">
            👑 Birthday King
        </button>

        <button onclick="funny('Cake first, responsibilities later! 🎂')">
            🎂 Cake Lover
        </button>

        <button onclick="funny('Professional troublemaker detected! 😂')">
            😂 Trouble Maker
        </button>
    </div>

    <div id="funny-message"></div>
</section>

<!-- LETTER -->

<section id="letter">
    <h2 class="section-title">A Little Letter For You 💌</h2>

    <div class="letter-paper">
        <h2>Dear Veeru,</h2>

        <p>
            First of all, HAPPY BIRTHDAY! ❤️
            <br><br>

            I honestly don't know how to put everything
            into words, but I'm really happy that I got
            to know you.
            <br><br>

            It's been two years since we became friends.
            We may be online friends, and we may not have
            met yet, but that doesn't make this friendship
            any less meaningful.
            <br><br>

            Thank you for being part of my little world.
            I hope this new chapter brings you success,
            peace, happiness and everything your heart
            wishes for.
            <br><br>

            Keep smiling, keep annoying people 😂,
            and never stop being yourself.
            <br><br>

            No matter where life takes us, I hope we
            always keep this friendship special.
            <br><br>

            Once again, Happy Birthday, Veeru! 🎂
        </p>

        <h2 class="script" style="margin-top:25px;">
            With lots of friendship 💗
        </h2>
    </div>
</section>

<!-- CAKE -->

<section id="cake-section">
    <h2 class="section-title">Make A Birthday Wish 🌟</h2>

    <p class="subtitle">
        Close your eyes, make a wish and tap the cake!
    </p>

    <div class="cake" onclick="blowCandles()">🎂</div>

    <h3 id="cake-message">
        Tap the cake to blow out your candles!
    </h3>
</section>

<!-- FINAL SURPRISE -->

<section id="final">
    <div style="font-size:65px;">🎁</div>

    <h1>One Last Thing...</h1>

    <p style="color:#e6d6ee;line-height:2;">
        Before you leave, there's one more little surprise.
    </p>

    <button class="main-btn" style="margin-top:30px;"
      onclick="revealSecret()">
        Open Your Secret Message 💌
    </button>

    <div class="secret" id="secret">
        <h2 class="script" style="font-size:30px;">
            Hey Veeru! 💗
        </h2>

        <p>
            Out of all the random people in this huge
            internet, I'm glad I got to know you.
            <br><br>

            Two years down, and here's to many more
            laughs, random talks and unforgettable
            friendship moments.
            <br><br>

            You deserve all the happiness in the world.
            Never forget that you're appreciated.
            <br><br>

            HAPPY BIRTHDAY, BESTIE! 🥹❤️
        </p>
    </div>
</section>

<footer>
    Made especially for Veeru 💗<br>
    A friendship that started online and became special.
</footer>

<script>

// Floating hearts

function createHeart() {
    const heart = document.createElement('div');
    heart.className = 'heart';
    heart.innerHTML = ['💗','💕','✨','💜'][Math.floor(Math.random()*4)];
    heart.style.left = Math.random()*100 + 'vw';
    heart.style.animationDuration = (6+Math.random()*6)+'s';

    document.body.appendChild(heart);

    setTimeout(() => heart.remove(), 12000);
}

setInterval(createHeart, 800);


// Start surprise

function startSurprise() {
    launchConfetti();

    document.getElementById('birthday').scrollIntoView({
        behavior: 'smooth'
    });
}


// Confetti

function launchConfetti() {
    const symbols = ['💗','✨','🎉','💕','🌸'];

    for(let i=0; i<70; i++) {
        const piece = document.createElement('div');

        piece.className = 'confetti';
        piece.innerHTML = symbols[Math.floor(Math.random()*symbols.length)];

        piece.style.left = Math.random()*100+'vw';
        piece.style.animationDuration = (2+Math.random()*3)+'s';

        document.body.appendChild(piece);

        setTimeout(() => piece.remove(), 5000);
    }
}


// Funny messages

function funny(message) {
    document.getElementById('funny-message').innerHTML = message;
}


// Cake interaction

let candlesBlown = false;

function blowCandles() {

    if(candlesBlown) return;

    candlesBlown = true;

    document.querySelector('.cake').innerHTML = '🍰';

    document.getElementById('cake-message').innerHTML =
    'Your wish is on its way! May all your dreams come true! 💗✨';

    launchConfetti();
}


// Secret message

function revealSecret() {

    document.getElementById('secret').style.display = 'block';

    launchConfetti();
}

</script>

</body>
</html>
