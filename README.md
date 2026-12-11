# Plz-kindly-open-this
This is the birthday wishes website.. u can wish your loved ones and surprise them(not the big surprise though). But still it will make em little bit happy
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday 🎂</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;700&family=Playfair+Display:wght@700&display=swap');

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    font-family: 'DM Sans', sans-serif;
    color: #39234c;
    background: linear-gradient(135deg, #ffe4ef, #e9ddff, #fff4df);
    display: flex;
    align-items: center;
    justify-content: center;
    overflow-x: hidden;
}

.card {
    width: 90%;
    max-width: 750px;
    padding: 40px 25px;
    text-align: center;
    border-radius: 30px;
    background: rgba(255,255,255,0.75);
    box-shadow: 0 15px 50px rgba(100,60,120,0.15);
}

.badge {
    background: #fff0f6;
    color: #a04c82;
    display: inline-block;
    padding: 10px 18px;
    border-radius: 30px;
    font-weight: bold;
}

h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(40px, 8vw, 75px);
    margin: 20px 0;
}

h1 span {
    color: #bd64a0;
}

p {
    line-height: 1.8;
}

.cake {
    font-size: 100px;
    animation: bounce 2s infinite;
}

@keyframes bounce {
    50% {
        transform: translateY(-12px);
    }
}

button {
    padding: 14px 22px;
    border: none;
    border-radius: 30px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    margin: 8px;
    transition: 0.3s;
}

button:hover {
    transform: scale(1.05);
}

.primary {
    background: linear-gradient(90deg, #c16bb0, #8d75d8);
    color: white;
}

.secondary {
    background: #f0e5ff;
    color: #77539c;
}

.message {
    display: none;
    margin-top: 25px;
    padding: 25px;
    border-radius: 20px;
    background: linear-gradient(135deg, #fff4fa, #f3edff);
}

.message.show {
    display: block;
    animation: appear 0.8s ease;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.signature {
    font-family: 'Playfair Display', serif;
    font-size: 24px;
    color: #a45195;
    margin-top: 20px;
}

.footer {
    margin-top: 25px;
    font-size: 12px;
    color: #927ca3;
}

.confetti {
    position: fixed;
    top: -10px;
    width: 10px;
    height: 14px;
    animation: fall 4s linear forwards;
}

@keyframes fall {
    to {
        transform: translateY(110vh) rotate(720deg);
        opacity: 0;
    }
}
</style>
</head>

<body>

<div class="card">

    <div class="badge">✨ A LITTLE CELEBRATION ✨</div>

    <h1>
        Happy Birthday<br>
        <span>to You!</span>
    </h1>

    <p>
        Today is all about smiles, sweet memories,
        new dreams, and a little extra magic.
        Make a wish! 🌟
    </p>

    <div class="cake">🎂</div>

    <button class="primary" onclick="surprise()">
        Open Your Surprise 🎁
    </button>

    <button class="secondary" onclick="celebrate()">
        Celebrate! 🎉
    </button>

    <div class="message" id="message">

        <p>
            May your day be filled with laughter that never ends,
            people who make you feel loved, and moments worth
            remembering forever. 💖
        </p>

        <p>
            May the year ahead bring you beautiful opportunities,
            peaceful days, exciting adventures, and every little
            thing your heart wishes for.
        </p>

        <p>
            Keep shining, keep smiling, and never stop being
            wonderfully you. 🌷
        </p>

        <div class="signature">
            With warm wishes,<br>
            from your friend Asim ✨
        </div>

    </div>

    <div class="footer">
        Made with HTML, CSS & JavaScript — and birthday magic.
    </div>

</div>

<script>

function surprise() {
    const msg = document.getElementById("message");

    msg.classList.toggle("show");

    celebrate();

}

function celebrate() {

    const colors = [
        "#ff86b7",
        "#a68bff",
        "#ffd166",
        "#7ddfc4",
        "#ff9e80"
    ];

    for (let i = 0; i < 100; i++) {

        const confetti = document.createElement("div");

        confetti.className = "confetti";

        confetti.style.left = Math.random() * 100 + "vw";

        confetti.style.background =
            colors[Math.floor(Math.random() * colors.length)];

        confetti.style.animationDuration =
            (2 + Math.random() * 3) + "s";

        document.body.appendChild(confetti);

        setTimeout(() => {
            confetti.remove();
        }, 5000);

    }

}

</script>

</body>
</html>
