<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For You Sonakshi ✨</title>
    <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>

    <style>
        :root { --p-bg: #fff0f6; --p-accent: #ff85a1; --p-dark: #d81b60; }
        body { margin: 0; background: radial-gradient(circle, #ffffff, #ffe4ef); height: 100vh; display: flex; justify-content: center; align-items: center; font-family: 'Poppins', sans-serif; overflow: hidden; position: relative; }

        /* Glow Borders */
        .glow-border { position: absolute; background: linear-gradient(90deg, transparent, rgba(255,133,161,0.5), transparent); display: none; z-index: 5; pointer-events: none; }
        .glow-top { top: 0; left: 0; width: 100%; height: 4px; animation: glowSlideH 3s infinite linear; }
        .glow-bottom { bottom: 0; left: 0; width: 100%; height: 4px; animation: glowSlideH 3s infinite linear reverse; }
        .glow-left { top: 0; left: 0; width: 4px; height: 100%; animation: glowSlideV 3s infinite linear reverse; }
        .glow-right { top: 0; right: 0; width: 4px; height: 100%; animation: glowSlideV 3s infinite linear; }
        @keyframes glowSlideH { 0% { background-position: -200% 0; } 100% { background-position: 200% 0; } }
        @keyframes glowSlideV { 0% { background-position: 0 -200%; } 100% { background-position: 0 200%; } }

        /* Candle Stage */
        .candle-container { text-align: center; cursor: pointer; z-index: 100; }
        .instruction-top { color: var(--p-dark); font-weight: 600; font-size: 1.5rem; margin-bottom: 5px; }
        .instruction-bottom { color: var(--p-dark); font-weight: 400; font-size: 1.1rem; margin-bottom: 40px; opacity: 0.8; }
        .candle { width: 35px; height: 110px; background: linear-gradient(#ff85a1, #d81b60); border-radius: 8px; position: relative; margin: 0 auto; }
        .flame { width: 20px; height: 30px; background: #ffcc00; border-radius: 50% 50% 20% 20%; position: absolute; top: -30px; left: 7.5px; animation: flicker 0.1s infinite alternate; box-shadow: 0 0 20px #ffcc00; }
        @keyframes flicker { 0% { transform: scale(1); } 100% { transform: scale(1.1) rotate(2deg); } }

        /* Card */
        .card { background: rgba(255, 255, 255, 0.75); backdrop-filter: blur(15px); border-radius: 40px; padding: 40px 25px; text-align: center; box-shadow: 0 20px 60px rgba(255,133,161,0.3); display: none; max-width: 400px; width: 85%; z-index: 10; border: 1px solid white; }
        h1 { font-family: 'Great Vibes', cursive; font-size: 4.2rem; color: var(--p-dark); margin: 10px 0; letter-spacing: 2px; }
        .wish { font-size: 1.05rem; color: #5d4037; line-height: 1.6; margin: 20px 0; min-height: 120px; text-align: center; }
        .footer-info { margin-top: 30px; border-top: 1px solid rgba(216,27,96,0.1); padding-top: 15px; font-size: 0.85rem; color: #5d4037; opacity: 0; }
        .scientist-note { font-style: italic; color: var(--p-dark); font-weight: 500; }
        .floating-element { position: absolute; pointer-events: none; opacity: 0.5; }
        
        /* YouTube Hidden */
        #yt-player-container { position: absolute; top: -1000px; left: -1000px; visibility: hidden; pointer-events: none; }
    </style>
</head>
<body>

    <div id="yt-player-container">
        <div id="player"></div>
    </div>

    <div class="glow-border glow-top"></div>
    <div class="glow-border glow-bottom"></div>
    <div class="glow-border glow-left"></div>
    <div class="glow-border glow-right"></div>

    <div class="candle-container" id="stage1" onclick="blowCandle()">
        <div class="instruction-top">Sonakshi, tap to blow</div>
        <div class="instruction-bottom">the candle & make a wish! ✨</div>
        <div class="candle"><div class="flame" id="flame"></div></div>
    </div>

    <div class="card" id="card">
        <div style="text-transform: uppercase; letter-spacing: 2px; color: var(--p-accent); font-weight: 600; font-size: 0.8rem;">Happy Birthday</div>
        <h1>Sonakshi</h1>
        <div class="wish" id="typewriter"></div>
        <div class="footer-info" id="footer">
            Created by <b>Ronak</b><br>
            <div class="scientist-note">Specially for Sonakshi Singh</div>
            <div style="font-size: 0.75rem; margin-top: 8px; opacity: 0.6;">(From your favorite Scientist 🔬)</div>
        </div>
    </div>

    <script>
        var tag = document.createElement('script');
        tag.src = "https://www.youtube.com/iframe_api";
        var firstScriptTag = document.getElementsByTagName('script')[0];
        firstScriptTag.parentNode.insertBefore(tag, firstScriptTag);

        let player;
        function onYouTubeIframeAPIReady() {
            player = new YT.Player('player', {
                height: '0', width: '0',
                videoId: 'VAdGW7QDJiU',
                playerVars: { 'autoplay': 0, 'controls': 0, 'start': 50 },
                events: { 'onReady': onPlayerReady }
            });
        }

        function onPlayerReady(event) { console.log("Music Engine Loaded"); }

        const message = "Wishing you a day with happiness and smiles. \n\nForever grateful to have you as my bestie 💖\nStay classy and always keep that pretty smile ✨";
        let index = 0;

        function playTypewriter() {
            if (index < message.length) {
                document.getElementById('typewriter').innerHTML += message.charAt(index) === "\n" ? "<br>" : message.charAt(index);
                index++;
                setTimeout(playTypewriter, 55);
            } else { gsap.to("#footer", { duration: 1, opacity: 1 }); }
        }

        function blowCandle() {
            document.getElementById('flame').style.display = 'none';
            
            // Interaction par music trigger karna browser policy ke liye zaruri hai
            if (player) {
                player.playVideo();
                player.setVolume(100);
            }
            
            setTimeout(() => {
                gsap.to("#stage1", { duration: 0.6, opacity: 0, scale: 0.8, onComplete: () => {
                    document.getElementById('stage1').style.display = 'none';
                    showCard();
                }});
            }, 300);
        }

        function showCard() {
            const card = document.getElementById('card');
            card.style.display = 'block';
            document.querySelectorAll('.glow-border').forEach(el => el.style.display = 'block');
            gsap.from(card, { duration: 1, y: 30, opacity: 0, ease: "back.out" });
            confetti({ particleCount: 150, spread: 70, origin: { y: 0.6 } });
            setTimeout(playTypewriter, 600);
        }

        // Decor Elements
        (function initDecor() {
            const elements = ['🦋', '✨', '💖', '🌸'];
            for(let i=0; i<25; i++) {
                let div = document.createElement('div');
                div.className = 'floating-element';
                div.innerHTML = elements[Math.floor(Math.random() * elements.length)];
                div.style.left = Math.random() * 100 + "vw";
                div.style.top = Math.random() * 100 + "vh";
                document.body.appendChild(div);
                gsap.to(div, { y: "random(-100, 100)", x: "random(-50, 50)", rotation: "random(-30, 30)", duration: "random(4, 7)", repeat: -1, yoyo: true, ease: "sine.inOut" });
            }
        })();
    </script>
</body>
</html>
