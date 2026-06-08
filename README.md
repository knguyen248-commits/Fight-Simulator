<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pose Fighting Game vs Boss</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #1a1a2e;
            color: #ffffff;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            margin: 0;
        }

        h2 { color: #e94560; margin-bottom: 10px; }

        .container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 20px;
            max-width: 1000px;
            width: 100%;
        }

        .camera-panel, .game-panel {
            background-color: #162447;
            border-radius: 12px;
            padding: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.5);
            text-align: center;
        }

        .camera-panel { flex: 1; min-width: 250px; max-width: 320px; }
        .game-panel { flex: 2; min-width: 450px; }

        canvas {
            border: 4px solid #0f3460;
            border-radius: 8px;
            background-color: #000;
            margin-bottom: 10px;
        }

        button {
            background-color: #e94560;
            color: white;
            border: none;
            padding: 12px 30px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 6px;
            cursor: pointer;
            transition: background 0.2s;
        }
        button:hover { background-color: #ff6b81; }

        /* Game UI Components */
        .battle-arena {
            display: flex;
            justify-content: space-between;
            margin-top: 20px;
        }

        .fighter-card {
            width: 45%;
            background: #1f4068;
            padding: 15px;
            border-radius: 8px;
        }

        .hp-bar-container {
            background-color: #1a1a2e;
            border-radius: 10px;
            height: 20px;
            width: 100%;
            margin-top: 10px;
            overflow: hidden;
        }

        .hp-bar {
            height: 100%;
            width: 100%;
            background-color: #4cd137;
            transition: width 0.3s ease;
        }

        .timer-section {
            margin: 20px 0;
            font-size: 24px;
            font-weight: bold;
            color: #fbc531;
        }

        .wheel-container {
            font-size: 18px;
            font-weight: bold;
            color: #00a8ff;
            background: #1a1a2e;
            padding: 10px;
            border-radius: 6px;
            margin: 10px 0;
            border: 2px dashed #00a8ff;
        }

        .action-status {
            font-style: italic;
            color: #dcdde1;
            margin-top: 5px;
            font-size: 15px;
        }

        .combat-log {
            background-color: #1a1a2e;
            border-left: 4px solid #e94560;
            padding: 12px;
            height: 100px;
            overflow-y: auto;
            text-align: left;
            font-family: monospace;
            font-size: 13px;
            margin-top: 15px;
            border-radius: 4px;
        }

        #label-container div {
            margin: 5px 0;
            font-size: 14px;
            background: rgba(255,255,255,0.1);
            padding: 3px 8px;
            border-radius: 4px;
        }
    </style>
</head>
<body>

    <h2>Teachable Machine Pose Fighter</h2>
    <button type="button" id="start-btn" onclick="init()">Start Game & Camera</button>
    <br>

    <div class="container">
        <div class="camera-panel">
            <h3>Pose Detection</h3>
            <div><canvas id="canvas"></canvas></div>
            <div id="label-container"></div>
        </div>

        <div class="game-panel">
            <div class="timer-section">
                Next Move In: <span id="cooldown-timer">20</span>s
            </div>

            <div class="battle-arena">
                <div class="fighter-card" id="player-card">
                    <h3>Player (You)</h3>
                    <div>HP: <span id="player-hp">100</span>/100</div>
                    <div class="hp-bar-container">
                        <div id="player-hp-bar" class="hp-bar"></div>
                    </div>
                    <div class="action-status">Locked Action: <strong id="player-intent" style="color:#4cd137;">None</strong></div>
                </div>

                <div class="fighter-card" id="boss-card">
                    <h3>The Boss</h3>
                    <div>HP: <span id="boss-hp">100</span>/100</div>
                    <div class="hp-bar-container">
                        <div id="boss-hp-bar" class="hp-bar"></div>
                    </div>
                    <div class="wheel-container">
                        Boss Wheel: <span id="boss-wheel">Spinning...</span>
                    </div>
                </div>
            </div>

            <h3>Combat Log</h3>
            <div class="combat-log" id="log-box">
                Game initialized. Click Start to begin your 20-second countdown rounds!
            </div>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@1.3.1/dist/tf.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@teachablemachine/pose@0.8/dist/teachablemachine-pose.min.js"></script>

    <script type="text/javascript">
        // Teachable Machine Setup
        const URL = "./my_model/";
        let model, webcam, ctx, labelContainer, maxPredictions;

        // Game State Variables
        let playerHP = 100;
        let bossHP = 100;
        const maxHP = 100;
        
        let playerAction = "None";
        let bossAction = "Punch";
        
        let cooldownTime = 20; 
        let gameInterval = null;
        let wheelInterval = null;
        let gameActive = false;

        const movesList = ["Punch", "Block", "Heal", "Shoot"];

        async function init() {
            document.getElementById("start-btn").style.display = "none";
            logMessage("Loading Pose Model & Camera...");

            const modelURL = URL + "model.json";
            const metadataURL = URL + "metadata.json";

            model = await tmPose.load(modelURL, metadataURL);
            maxPredictions = model.getTotalClasses();

            const size = 200;
            const flip = true; 
            webcam = new tmPose.Webcam(size, size, flip); 
            await webcam.setup(); 
            await webcam.play();
            window.requestAnimationFrame(loop);

            const canvas = document.getElementById("canvas");
            canvas.width = size; canvas.height = size;
            ctx = canvas.getContext("2d");
            labelContainer = document.getElementById("label-container");
            for (let i = 0; i < maxPredictions; i++) { 
                labelContainer.appendChild(document.createElement("div"));
            }

            // Fire up game loops
            gameActive = true;
            logMessage("Battle Started! Hold your pose to select an action.");
            startNewRound();
        }

        async function loop(timestamp) {
            webcam.update(); 
            await predict();
            window.requestAnimationFrame(loop);
        }

        async function predict() {
            const { pose, posenetOutput } = await model.estimatePose(webcam.canvas);
            const prediction = await model.predict(posenetOutput);

            let highestPredictionName = "";
            let highestPredictionVal = 0;

            for (let i = 0; i < maxPredictions; i++) {
                const className = prediction[i].className;
                const probability = prediction[i].probability;
                labelContainer.childNodes[i].innerHTML = className + ": " + probability.toFixed(2);
                
                // Track the posture with highest certainty
                if (probability > highestPredictionVal) {
                    highestPredictionVal = probability;
                    highestPredictionName = className;
                }
            }

            // Lock in player move if confidence is greater than 85%
            // CRITICAL: Ensure your Teachable Machine class names match "Punch", "Block", "Heal", "Shoot" exactly (case-sensitive)
            if (gameActive && highestPredictionVal > 0.85 && movesList.includes(highestPredictionName)) {
                playerAction = highestPredictionName;
                document.getElementById("player-intent").innerText = playerAction;
            }

            drawPose(pose);
        }

        function drawPose(pose) {
            if (webcam.canvas) {
                ctx.drawImage(webcam.canvas, 0, 0);
                if (pose) {
                    const minPartConfidence = 0.5;
                    tmPose.drawKeypoints(pose.keypoints, minPartConfidence, ctx);
                    tmPose.drawSkeleton(pose.keypoints, minPartConfidence, ctx);
                }
            }
        }

        /* --- GAME MECHANICS ENGINE --- */

        function startNewRound() {
            cooldownTime = 20;
            document.getElementById("cooldown-timer").innerText = cooldownTime;
            playerAction = "None";
            document.getElementById("player-intent").innerText = "None";

            // 1. Setup the 20-second countdown countdown interval
            clearInterval(gameInterval);
            gameInterval = setInterval(() => {
                cooldownTime--;
                document.getElementById("cooldown-timer").innerText = cooldownTime;
                
                if (cooldownTime <= 0) {
                    clearInterval(gameInterval);
                    clearInterval(wheelInterval);
                    executeSimultaneousTurn();
                }
            }, 1000);

            // 2. Setup visual Boss Random Wheel spinning effect
            clearInterval(wheelInterval);
            wheelInterval = setInterval(() => {
                const randomVisualMove = movesList[Math.floor(Math.random() * movesList.length)];
                document.getElementById("boss-wheel").innerText = randomVisualMove.toUpperCase();
            }, 150);
        }

        function executeSimultaneousTurn() {
            if (!gameActive) return;

            // Final lock on Boss Choice
            bossAction = movesList[Math.floor(Math.random() * movesList.length)];
            document.getElementById("boss-wheel").innerText = bossAction.toUpperCase();

            logMessage(`--- TIME UP! Resolution ---`);
            logMessage(`You cast: ${playerAction.toUpperCase()} | Boss cast: ${bossAction.toUpperCase()}`);

            // Base Damages
            let playerBaseDamage = 0;
            if (playerAction === "Punch") playerBaseDamage = 20;
            if (playerAction === "Shoot") playerBaseDamage = 50;

            let bossBaseDamage = 0;
            if (bossAction === "Punch") bossBaseDamage = 20;
            if (bossAction === "Shoot") bossBaseDamage = 50;

            // Apply healing calculations first
            if (playerAction === "Heal") {
                playerHP = Math.min(maxHP, playerHP + 15);
                logMessage("You healed (+15 HP)");
            }
            if (bossAction === "Heal") {
                bossHP = Math.min(maxHP, bossHP + 15);
                logMessage("Boss healed (+15 HP)");
            }

            // Apply Block reductions (80% mitigation means taking 20% remaining damage)
            if (playerAction === "Block" && bossBaseDamage > 0) {
                bossBaseDamage = bossBaseDamage * 0.20;
                logMessage("You perfectly Blocked! Subtracted 80% damage.");
            }
            if (bossAction === "Block" && playerBaseDamage > 0) {
                playerBaseDamage = playerBaseDamage * 0.20;
                logMessage("Boss Blocked your attack! Subtracted 80% damage.");
            }

            // Inflict Final damage
            if (playerBaseDamage > 0) {
                bossHP = Math.max(0, bossHP - playerBaseDamage);
                logMessage(`You hit Boss for ${playerBaseDamage} damage.`);
            }
            if (bossBaseDamage > 0) {
                playerHP = Math.max(0, playerHP - bossBaseDamage);
                logMessage(`Boss hit you for ${bossBaseDamage} damage.`);
            }

            // Update UI Bars
            updateDOMStatus();

            // Evaluate Win/Loss Conditions
            if (playerHP <= 0 && bossHP <= 0) {
                logMessage("💥 MUTUAL DESTRUCTION! It's a draw!");
                endGame();
            } else if (bossHP <= 0) {
                logMessage("🏆 VICTORY! You defeated the Boss!");
                endGame();
            } else if (playerHP <= 0) {
                logMessage("💀 DEFEAT! The Boss crushed you.");
                endGame();
            } else {
                // No one died, loop to the next round
                startNewRound();
            }
        }

        function updateDOMStatus() {
            document.getElementById("player-hp").innerText = playerHP;
            document.getElementById("boss-hp").innerText = bossHP;

            document.getElementById("player-hp-bar").style.width = playerHP + "%";
            document.getElementById("boss-hp-bar").style.width = bossHP + "%";
        }

        function logMessage(msg) {
            const logBox = document.getElementById("log-box");
            logBox.innerHTML += `<br>> ${msg}`;
            logBox.scrollTop = logBox.scrollHeight;
        }

        function endGame() {
            gameActive = false;
            clearInterval(gameInterval);
            clearInterval(wheelInterval);
            document.getElementById("cooldown-timer").innerText = "Game Over";
            document.getElementById("start-btn").style.display = "inline-block";
            document.getElementById("start-btn").innerText = "Play Again";
            // Reset base stats for next restart
            playerHP = 100;
            bossHP = 100;
        }
    </script>
</body>
</html>