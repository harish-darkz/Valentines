<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Forever Valentine</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600&family=Quicksand:wght@400;500&display=swap');

        body {
            font-family: 'Quicksand', sans-serif;
            background: #fff0f3;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
        }

        .container {
            background: white;
            padding: 40px;
            border-radius: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.08);
            text-align: center;
            width: 85%;
            max-width: 450px;
            z-index: 10;
            position: relative;
        }

        h1 { font-family: 'Dancing Script', cursive; color: #d63384; font-size: 2.2rem; }
        
        /* Fixed height container for the buttons so they don't jump around */
        .btn-wrapper { 
            position: relative; 
            height: 200px; 
            display: flex; 
            justify-content: center; 
            align-items: center; 
            margin-top: 20px;
        }

        button {
            padding: 12px 28px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            font-weight: 600;
            font-family: 'Quicksand', sans-serif;
        }

        #yesBtn { 
            background: #ff4d6d; 
            color: white; 
            z-index: 100; 
            transition: transform 0.3s ease;
            position: relative;
        }

        #noBtn { 
            background: #eee; 
            color: #555; 
            z-index: 50;
            position: absolute; /* Allows it to move independently */
            transition: all 0.2s ease;
        }

        /* Modal Styles */
        .modal { 
            display: none; 
            position: fixed; 
            inset: 0; 
            background: rgba(255, 255, 255, 0.98); 
            z-index: 1000; 
            padding: 20px;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }

        .letter-box { max-width: 500px; text-align: left; font-family: 'Dancing Script', cursive; font-size: 1.3rem; line-height: 1.6; color: #333; }
        .gift-grid { display: grid; gap: 15px; width: 100%; max-width: 300px; margin-top: 20px; }
        .gift-btn { background: #fff; border: 2px solid #ff4d6d; color: #ff4d6d; padding: 15px; border-radius: 15px; }
        .gift-btn:hover { background: #ff4d6d; color: white; }
        input { padding: 12px; border: 2px solid #ffcfdf; border-radius: 10px; width: 80%; margin: 10px 0; outline: none; }
        .hidden { display: none; }
        #congratsText { font-family: 'Dancing Script', cursive; color: #ff4d6d; font-size: 2.5rem; display: none; z-index: 2000; position: absolute; top: 15%; text-align: center; width: 100%; }
    </style>
</head>
<body>

    <h1 id="congratsText">Congratulations! ❤️</h1>

    <audio id="mySong" loop preload="auto">
        <source src="song.mp3" type="audio/mpeg">
    </audio>

    <div class="container" id="mainPage">
        <h1>Will you be my Valentine?</h1>
        <div class="btn-wrapper">
            <button id="yesBtn" onclick="initMusic()">Yes</button>
            <button id="noBtn" onclick="dodge()" onmouseover="dodge()" style="left: 60%;">No</button>
        </div>
    </div>

    <div id="step1" class="modal">
        <h1>You have a letter! ❤️</h1>
        <button id="yesBtn" onclick="startLetter()">Open the Letter</button>
    </div>

    <div id="letterModal" class="modal">
        <div id="para1" class="letter-box">
            <p>"I was just thinking about our life and how much I appreciate the way we’ve grown together. Even though our journey started as a mix of love and an arranged marriage, it’s become something so naturally 'us' over this past year. I love the simple, everyday life we’ve built and how comfortable we are in our own little world. I’m just really happy to be doing life with you by my side."</p>
            <hr>
            <p style="font-family: sans-serif; font-size: 0.9rem; text-align: center;">What is our favorite car to unlock the next part?</p>
            <center>
                <input type="text" id="carInput" placeholder="Answer here..."><br>
                <button id="yesBtn" onclick="checkCar()" style="transform: scale(1) !important;">Unlock</button>
            </center>
        </div>

        <div id="para2" class="letter-box hidden">
            <p>"Our life together feels like a masterpiece in progress—a beautiful blend of shared dreams, quiet mornings, and the unwavering comfort of knowing we're always on the same team. It isn't just about the big milestones we've reached, but the way we've built a sanctuary in the small, everyday moments. I love the history we've written so far and the way our paths have woven into a single, extraordinary story. Every day with you is a reminder that the best place to be is simply wherever we are together."</p>
            <center><button id="yesBtn" onclick="showGifts()" style="transform: scale(1) !important;">Choose your Gift ✨</button></center>
        </div>

        <div id="gifts" class="hidden" style="text-align: center;">
            <h1 id="giftTitle">Pick Your Gift 🎁</h1>
            <p id="giftSub">Choose wisely, you can only pick one!</p>
            <div class="gift-grid" id="giftGrid">
                <button class="gift-btn" onclick="giftChosen('a Hair Dryer')">Gift 1</button>
                <button class="gift-btn" onclick="giftChosen('a new Bag')">Gift 2</button>
                <button class="gift-btn" onclick="askCustom()">Gift 3</button>
            </div>
            <div id="customBox" class="hidden">
                <input type="text" id="wish" placeholder="What do you want?">
                <br>
                <button id="yesBtn" onclick="finishCustom()" style="transform: scale(1) !important;">Submit Wish</button>
            </div>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.5.1/dist/confetti.browser.min.js"></script>
    <script>
        let yesScale = 1;
        const audio = document.getElementById('mySong');

        function dodge() {
            const no = document.getElementById('noBtn');
            const yes = document.getElementById('yesBtn');

            // Calculate random positions but keep it within the screen
            const padding = 100;
            const x = Math.random() * (window.innerWidth - padding * 2) + padding;
            const y = Math.random() * (window.innerHeight - padding * 2) + padding;

            no.style.position = 'fixed';
            no.style.left = x + 'px';
            no.style.top = y + 'px';

            // Make Yes button bigger
            yesScale += 0.35;
            yes.style.transform = `scale(${yesScale})`;
        }

        function initMusic() {
            // Browsers need this interaction to allow audio
            audio.play().then(() => {
                audio.pause();
                audio.currentTime = 0;
            }).catch(e => console.log("Audio waiting..."));
            
            document.getElementById('step1').style.display = 'flex';
        }

        function startLetter() {
            audio.play();
            document.getElementById('step1').style.display = 'none';
            document.getElementById('letterModal').style.display = 'flex';
        }

        function checkCar() {
            const val = document.getElementById('carInput').value.toLowerCase();
            if(val.includes("bmw m4") || val.includes("m4")) {
                document.getElementById('para1').classList.add('hidden');
                document.getElementById('para2').classList.remove('hidden');
            } else {
                alert("Incorrect! Think about our favorite car...");
            }
        }

        function showGifts() {
            document.getElementById('para2').classList.add('hidden');
            document.getElementById('gifts').classList.remove('hidden');
        }

        function askCustom() {
            document.getElementById('giftGrid').classList.add('hidden');
            document.getElementById('giftTitle').innerText = "Gift 3 Selected";
            document.getElementById('giftSub').innerText = "You chose the mystery wish!";
            document.getElementById('customBox').classList.remove('hidden');
        }

        function giftChosen(item) {
            document.getElementById('giftGrid').classList.add('hidden');
            document.getElementById('giftTitle').innerText = "You've Chosen!";
            document.getElementById('giftSub').innerText = "I'm getting you " + item + "! ❤️";
            celebrate();
        }

        function finishCustom() {
            const wish = document.getElementById('wish').value;
            if(wish) {
                document.getElementById('customBox').classList.add('hidden');
                document.getElementById('giftSub').innerText = "Your wish for '" + wish + "' is my command!";
                celebrate();
            }
        }

        function celebrate() {
            document.getElementById('congratsText').style.display = 'block';
            var duration = 5 * 1000;
            var end = Date.now() + duration;

            (function frame() {
              confetti({ particleCount: 7, angle: 60, spread: 55, origin: { x: 0 }, colors: ['#ff4d6d', '#ffb6c1'] });
              confetti({ particleCount: 7, angle: 120, spread: 55, origin: { x: 1 }, colors: ['#ff4d6d', '#ffb6c1'] });
              if (Date.now() < end) { requestAnimationFrame(frame); }
            }());
        }
    </script>
</body>
</html>
