<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>A letter for my favourite person</title>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600&family=Lora&display=swap" rel="stylesheet">
<style>
:root{box-sizing:border-box;color-scheme:dark;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
*{box-sizing:inherit}
body{margin:0;min-height:100vh;background:#1d0b2e;color:#ffe9ee;font-family:Lora,Georgia,serif;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:24px 16px;overflow-x:hidden}
canvas{position:fixed;inset:0;width:100%;height:100%;z-index:-1}
h1{font:600 2rem 'Dancing Script',cursive;text-align:center;margin:0 0 70px}
#env{width:min(320px,90vw);aspect-ratio:3/2;position:relative;background:#d9607d;border:0;padding:0;cursor:pointer;perspective:800px;box-shadow:0 20px 50px #0008}
.flap{position:absolute;inset:0 0 auto;height:60%;background:#e8798f;clip-path:polygon(0 0,100% 0,50% 100%);transform-origin:top;transition:transform .9s;z-index:3}
.front{position:absolute;inset:0;background:#c94d6c;clip-path:polygon(0 0,50% 55%,100% 0,100% 100%,0 100%);z-index:2}
.paper{position:absolute;inset:8% 7%;background:#fff6ee;transition:transform .9s .8s;z-index:1}
.seal{position:absolute;left:50%;top:56%;translate:-50% -50%;font-size:2.6rem;z-index:4;transition:opacity .3s}
.open .flap{transform:rotateX(180deg);z-index:0}
.open .paper{transform:translateY(-55%)}
.open .seal{opacity:0}
#hint{margin-top:22px}
#letter{display:none;max-width:560px;width:100%;background:#fff6ee;color:#3c1830;padding:30px 22px;border-radius:4px;line-height:1.8;box-shadow:0 20px 60px #0009;animation:up 1s}
#letter h2{font:600 1.9rem 'Dancing Script',cursive;margin:0 0 8px}
.sign{font:600 1.6rem 'Dancing Script',cursive;text-align:right}
@keyframes up{from{opacity:0;transform:translateY(60px)}}
@media(prefers-reduced-motion:reduce){*{transition:none!important;animation:none!important}}
#player iframe{width:min(360px,90vw);height:202px;border:0;margin-top:20px}
</style>
</head>
<body>
<canvas id="c" aria-hidden="true"></canvas>
<div id="start" style="display:contents">
<h1>You have a letter 💌</h1>
<button id="env" aria-label="Open the letter"><span class="paper"></span><span class="front"></span><span class="flap"></span><span class="seal">❤️</span></button>
<p id="hint">Tap the heart to open</p>
</div>
<article id="letter">
<h2>To my favourite person 🥹❤️</h2>
<p>I have so many things to tell you, and a small text message never feels big enough to hold them. So I made you this little place, just for you.</p>
<p>You are my favourite person. Not because everything is always perfect, but because even on an ordinary day, you are the one I want to tell it to. A funny thing, a tired moment, a small win: my mind goes to you first.</p>
<p>Distance is not easy. We have met only three times, and I still think about those meetings. So much of us lives inside messages, and messages can’t show my face, my voice, or how carefully I read your words.</p>
<p>If my warmth has not always reached you, I want you to know it was there. I am still learning how to show it, and I want to learn it the way that feels right to you. Tell me what makes you feel cared for. I will listen.</p>
<p>Thank you for your smile, your honesty, and the way you can change my whole mood with one message. Thank you for being you.</p>
<p>I don’t want to promise you a perfect story. I want to promise you effort: to be patient, to be kind, to ask how you are and really wait for the answer.</p>
<p>Wherever you are while reading this, I hope you feel a little closer to m
