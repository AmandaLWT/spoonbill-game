<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Black-faced Spoonbills' Flying Journey</title>
    <style>
        /* Global Settings and Desktop Layout */
        body {
            font-family: 'Roboto', 'Arial', sans-serif;
            background: linear-gradient(to bottom, #74b9ff, #a2d2ff); 
            color: #212121;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            min-height: 100vh;
            overflow-y: auto;
        }

        /* Main Container */
        .container {
            width: 90%; 
            max-width: 1400px;
            background: #ffffff;
            padding: 0;
            border-radius: 25px; 
            box-shadow: 0 15px 30px rgba(0,0,0,0.3);
            position: relative;
            overflow: hidden;
            border: 5px solid #4CAF50;
            display: grid;
            grid-template-columns: 350px 1fr; 
            min-height: calc(100vh - 40px);
        }

        /* Left Panel (Status Bar) */
        .left-panel {
            background: #F5F5F5;
            padding: 25px;
            text-align: center;
            border-right: 1px solid #E0E0E0;
            display: flex;
            flex-direction: column;
            gap: 20px;
        }

        /* Right Panel (Game Content) */
        .right-panel {
            padding: 30px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            align-items: stretch;
        }

        /* Game Title */
        h1 {
            color: #3F51B5;
            font-size: 2em;
            margin-bottom: 5px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
            padding-bottom: 10px;
        }
        h1::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background-color: #4CAF50;
            border-radius: 2px;
            margin: 10px auto 0;
        }
        .subtitle {
            font-style: italic;
            color: #607D8B;
            margin-bottom: 15px;
            font-size: 1em;
        }

        /* --- Map Area START --- */
        #map-area {
            width: 100%;
            height: 450px;
            background-color: #E0F2F7;
            border-radius: 15px;
            position: relative;
            border: 3px solid #64B5F6;
            box-shadow: inset 0 2px 4px rgba(0,0,0,0.1);
            flex-grow: 1;
            margin-bottom: 0;
            overflow: hidden; 
            transform: translateX(-15px);
            width: calc(100% + 30px); 
        }

        .map-dot { width: 12px; height: 12px; background-color: #F44336; border-radius: 50%; position: absolute; transform: translate(-50%, -50%); border: 2px solid white; z-index: 5; box-shadow: 0 0 5px rgba(0,0,0,0.3); }
        .map-dot.current { background-color: #FFC107; }
        .map-dot:last-child { background-color: #4CAF50; }

        /* Map Label positioning */
        .map-label {
            position: absolute;
            white-space: nowrap;
            font-size: 1em; 
            font-weight: bold;
            color: #3F51B5;
            background-color: rgba(255, 255, 255, 0.95); 
            padding: 4px 7px;
            border-radius: 5px;
            border: 1px solid #64B5F6;
            pointer-events: none;
            transition: all 0.3s ease;
            text-align: left;
            z-index: 6;
        }
        
        #spoonbill-icon {
            font-size: 24px;
            position: absolute;
            z-index: 10;
            transform: translate(-50%, -50%);
            transition: all 2s ease-in-out;
            filter: drop-shadow(0 2px 2px rgba(0,0,0,0.5));
        }
        /* --- Map Area END --- */

        /* Status Bar */
        .rpg-status-bar {
            background: linear-gradient(to right, #4CAF50, #8BC34A);
            padding: 12px 20px;
            border-radius: 15px;
            display: flex;
            flex-direction: column;
            gap: 10px;
            font-size: 1.1em;
            font-weight: bold;
            color: #ffffff;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
            margin-top: 20px;
        }
        .rpg-status-bar div { display: flex; align-items: center; justify-content: space-between; }


        /* Game Card (Right Panel Content) */
        .rpg-card {
            background: #fdfdfd;
            border: 2px solid #BBDEFB;
            padding: 25px;
            border-radius: 18px;
            box-shadow: 0 6px 12px rgba(0,0,0,0.1);
            display: none;
            opacity: 0;
            transform: translateY(20px);
            transition: transform 0.3s ease-in-out, opacity 0.3s ease-in-out;
        }
        .rpg-card.active {
            display: block;
            opacity: 1;
            transform: translateY(0);
        }
        .rpg-card h2 { 
            color: #2196F3; 
            font-size: 2.5em; 
            margin-bottom: 25px; 
            border-bottom: 1px dashed #E0F2F7; 
            padding-bottom: 10px; 
            font-weight: bold;
        }
        .scenario-image { width: 100%; height: 280px; overflow: hidden; border-radius: 12px; box-shadow: 0 3px 6px rgba(0,0,0,0.15); margin-bottom: 20px; border: 3px solid #64B5F6; }
        .scenario-image img { width: 100%; height: 100%; object-fit: cover; }
        .scenario-text { 
            font-size: 1.4em; 
            padding: 18px; 
            background-color: #E3F2FD; 
            border-left: 6px solid #2196F3; 
            border-radius: 8px; 
            text-align: left; 
            line-height: 1.6; 
        }
        .rpg-card > p {
            font-size: 1.3em !important; 
            font-weight: bold; 
            color: #3F51B5; 
            margin-top: 25px !important;
        }
        .choices button {
            display: flex; align-items: center; width: calc(100% - 20px); text-align: left;
            padding: 18px 20px; background: linear-gradient(to right, #90CAF9, #BBDEFB); color: #1976D2; border: none;
            border-radius: 12px; margin: 15px 0; cursor: pointer; font-size: 1.3em; 
            box-shadow: 0 2px 4px rgba(0,0,0,0.15); transition: all 0.2s ease-in-out; font-weight: bold;
        }
        .choices button:disabled { background: #CFD8DC; color: #78909C; cursor: not-allowed; box-shadow: none; }


        /* Popup Result Card CSS */
        #result-popup {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(5px);
            z-index: 2000;
            display: none;
            justify-content: center;
            align-items: center;
        }

        .popup-card {
            background: #ffffff;
            border-radius: 20px;
            padding: 40px;
            width: 80%;
            max-width: 550px;
            text-align: center;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
            transform: scale(0.8);
            opacity: 0;
            animation: popup-bounce 0.4s cubic-bezier(0.68, -0.55, 0.265, 1.55) forwards;
        }

        .popup-card.success { border: 5px solid #4CAF50; }
        .popup-card.failure { border: 5px solid #F44336; }
        .popup-card.final-success { border: 5px solid gold; } 

        .popup-icon {
            font-size: 4em;
            margin-bottom: 15px;
            animation: pulse-icon 1.5s infinite alternate;
        }
        .popup-card.success .popup-icon { color: #4CAF50; }
        .popup-card.failure .popup-icon { color: #F44336; }
        .popup-card.final-success .popup-icon { color: gold; }

        .popup-title {
            font-size: 2.2em;
            font-weight: bold;
            margin-bottom: 10px;
        }
        .popup-score {
            font-size: 1.5em;
            font-weight: 700;
            color: #3F51B5;
            margin-top: 10px;
        }

        .popup-text {
            font-size: 1.2em;
            color: #444;
            margin-bottom: 25px;
            line-height: 1.5;
        }

        .popup-confirm-btn {
            background: linear-gradient(to right, #2196F3, #64B5F6);
            color: white;
            font-size: 1.2em;
            padding: 12px 30px;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: background 0.2s, transform 0.1s;
            font-weight: bold;
            box-shadow: 0 4px 8px rgba(33, 150, 243, 0.4);
        }
        .popup-confirm-btn.final {
             background: linear-gradient(to right, #FFCA28, #FF8F00);
             box-shadow: 0 4px 8px rgba(255, 143, 0, 0.4);
        }
        .popup-confirm-btn:hover { background: linear-gradient(to right, #64B5F6, #2196F3); transform: translateY(-2px); }

        /* Popup Animations */
        @keyframes popup-bounce {
            100% {
                transform: scale(1);
                opacity: 1;
            }
        }
        @keyframes pulse-icon {
            from { transform: scale(1); }
            to { transform: scale(1.1); }
        }
    </style>
</head>
<body>

<div class="container">
    <div class="left-panel">
        <h1>Black-faced Spoonbills' Flying Journey</h1>
        <p class="subtitle">Every choice you make is a safeguard for the migratory birds!</p>

        <div id="map-area">
            <div id="spoonbill-icon">🐤</div>
        </div>
        
        <div class="rpg-status-bar">
            <div><span>📍 Current Location:</span><span id="current-stage-name">Korea (Departure)</span></div>
            <div><span>📈 Migration Progress:</span><span><span id="knowledge-points">0</span> / 5</span></div>
        </div>
    </div>

    <div class="right-panel">
        <div id="game-area">
        </div>
    </div>
</div>

<div id="result-popup">
    <div class="popup-card">
        <div class="popup-icon"></div>
        <div class="popup-title"></div>
        <div class="popup-score"></div> 
        <div class="popup-text"></div>
        <button class="popup-confirm-btn">Fly to the Next Stop ✈️</button>
    </div>
</div>


<script>
    // --- Game Data (Updated with new text and Q5 stage name) ---
    const rawGameData = [
        { 
            stage: "Korea: Departure", 
            scenario: "It is cold now, and it is time to leave. Why do Black-faced Spoonbills need to fly to the south?", 
            image: "https://i.imgur.com/nJg9yBL.png", 
            actions: [
                { text: "【Food and Warmth】It is too cold in winter. The south is warm and has a lot of food.", correct: true, feedback: "Right! When it is cold, there is less food. The birds fly to warmer places to eat. This helps them stay alive." }, // 1. Warmmth -> Warmth
                { text: "【Southern Travel】They just want to take a trip to the south. No special reason.", correct: false, feedback: "Wrong! They fly to live, not for fun. Flying takes a lot of energy, so they must have a good reason." }, 
                { text: "【Social Needs】They are lonely because there are no other birds in the north.", correct: false, feedback: "Wrong! The main reasons are the cold weather and finding food. Not because they feel lonely." }
            ] 
        },
        { 
            stage: "Japan: Garbage Bay", 
            scenario: "You are tired from flying over the sea. At the river, you see plastic bags and oil floating on the water. It is very dirty.", 
            image: "https://i.imgur.com/gA40CA6.png", 
            actions: [
                { text: "【Cleverly Avoid】Do not touch the dirty water.", correct: true, feedback: "Right! Oil and plastic can stick to your feathers. This makes it hard to fly and keeps you from staying warm. You must stay away!" }, // 2. Shortened action text
                { text: "【Clear and Land】Use your beak to pick up some plastic, then land in the water.", correct: false, feedback: "Wrong! You might eat the plastic by mistake, or get stuck in it. Oil is also hard to wash off your feathers." }, 
                { text: "【Too Tired】You are too tired. Just land quickly and sleep in the dirty water.", correct: false, feedback: "Wrong! Resting in dirty water can make you very sick and even die. Safety is most important." }
            ] 
        },
        { 
            stage: "China: Habitat Loss", 
            scenario: "You hear loud machine noises. Humans are covering the wetland with dirt to build new houses. A good resting spot is gone!", // 3. tidal flat -> wetland
            image: "https://i.imgur.com/K4GAWEc.png", 
            actions: [
                { text: "【Fly Away】Remember: When people destroy wetlands, the Black-faced Spoonbills lose their food and rest stops. This is a huge danger!", correct: true, feedback: "Right! Wetlands are very important rest and food places. Losing them is one of the biggest problems for the Spoonbills." }, // 4. 【Knowledge Point】 -> 【Fly Away】
                { text: "【Don't Care】The wetland is gone. We will just find another place to rest.", correct: false, feedback: "Wrong! The birds have a fixed flying path. Losing a key spot can make it much harder for them to survive the trip." }, 
                { text: "【Selfish】This only hurts other birds. It is fine for our Black-faced Spoonbills.", correct: false, feedback: "Wrong! All birds need these wetlands. If the ecosystem breaks, it hurts everyone." }
            ] 
        },
        { 
            stage: "Taiwan: Fish Pond Choice", 
            scenario: "You see two fish ponds: one is a clean, the other has many bad chemicals.", // 5. Simplified scenario
            image: "https://i.imgur.com/lr0zo1c.png", 
            actions: [
                { text: "【Health Priority】Choose the safe ecological pond. The food here is clean and has no bad chemicals.", correct: true, feedback: "Right! Ecological ponds have healthy food chains without poisons. This is the best and safest choice for the migratory birds." }, 
                { text: "【Greedy】Choose the chemical pond. It looks like it has the most fish, even if it is dangerous.", correct: false, feedback: "Wrong! The chemicals will make you sick. A lot of fish is not worth the long-term danger to your health." }, 
                { text: "【No Eating】Just drink water and do not eat any fish, to be safe.", correct: false, feedback: "Wrong! You need lots of energy to fly. You must eat! It is better to choose a safe place to find food." }
            ] 
        },
        { 
            stage: "Hong Kong: Mai Po Nature Reserve", // 6. Updated stage name
            scenario: "You have arrived safely at Mai Po! This is a protected wetland. What must people do to keep Mai Po safe forever?", 
            image: "https://i.imgur.com/EPkWAw9.png", 
            actions: [
                { text: "【Guardian】Tell people that protecting wetlands cleans the water and keeps the air cool, which helps both humans and animals.", correct: true, feedback: "Right! Protecting wetlands is a long job. When people know why wetlands are important, the Spoonbills will always have a safe home." }, 
                { text: "【Indifferent】Wetlands are only for birds. People do not need to care.", correct: false, feedback: "Wrong! Wetlands are good for people too, like helping to stop floods and cleaning our drinking water." }, 
                { text: "【Destruction】Throw rubbish and have big parties next to the wetland.", correct: false, feedback: "Wrong! This will quickly hurt and destroy the home of the birds." }
            ] 
        }
    ];

    // --- Map Coordinates and Names (5 stages, names changed) ---
    const mapCoordinates = [
        { top: 10, left: 50, name: "#1 Korea" },
        { top: 30, left: 65, name: "#2 Japan" },
        { top: 50, left: 30, name: "#3 China" },
        { top: 70, left: 70, name: "#4 Taiwan" },
        { top: 90, left: 45, name: "#5 Hong Kong" }
    ];

    // --- Utility Functions ---
    function shuffleArray(array) {
        for (let i = array.length - 1; i > 0; i--) {
            const j = Math.floor(Math.random() * (i + 1));
            [array[i], array[j]] = [array[j], array[i]];
        }
    }
    
    // --- Function: Extract Stage Name (Simplifies text for status bar) ---
    function extractStageName(fullStageText) {
        // Looks for the part before the colon (:)
        const match = fullStageText.match(/([^：:]+)/); 
        if (match) {
            return match[0].trim();
        }
        return fullStageText;
    }


    // --- Game State Variables ---
    let currentQuestionIndex = 0;
    let knowledgePoints = 0;
    const TOTAL_QUESTIONS = rawGameData.length; // Now 5
    const SUCCESS_SCORE = 4;
    let hasAnsweredCurrentQuestion = false;

    // Shuffle choices
    const gameData = JSON.parse(JSON.stringify(rawGameData)); 
    gameData.forEach(q => shuffleArray(q.actions));
    
    // --- DOM Element References ---
    const kpDisplay = document.getElementById('knowledge-points');
    const stageNameDisplay = document.getElementById('current-stage-name');
    const gameArea = document.getElementById('game-area');
    const spoonbillIcon = document.getElementById('spoonbill-icon');
    const mapArea = document.getElementById('map-area');
    const resultPopup = document.getElementById('result-popup');
    const popupCard = resultPopup.querySelector('.popup-card');
    const popupIcon = resultPopup.querySelector('.popup-icon');
    const popupTitle = resultPopup.querySelector('.popup-title');
    const popupText = resultPopup.querySelector('.popup-text');
    const popupScore = resultPopup.querySelector('.popup-score');
    const confirmBtn = resultPopup.querySelector('.popup-confirm-btn');


    // --- Function: Initialize Map ---
    function initializeMap() {
        mapArea.innerHTML = ''; 
        mapArea.appendChild(spoonbillIcon);

        // 1. Place all dots and labels
        mapCoordinates.forEach((coord, index) => {
            const dot = document.createElement('div');
            dot.className = `map-dot`;
            dot.style.top = `${coord.top}%`;
            dot.style.left = `${coord.left}%`;
            dot.id = `map-dot-${index}`;
            mapArea.appendChild(dot);
            
            // Label
            const label = document.createElement('span');
            label.className = `map-label`;
            label.textContent = coord.name;
            label.style.top = `${coord.top}%`;
            label.style.left = `${coord.left}%`;
            
            let labelXOffset = 10; 
            let labelYOffset = -50;
            
            if (coord.left > 75) { 
                labelXOffset = -105; 
            } else if (coord.left < 25) { 
                 labelXOffset = 10; 
            }
            if (coord.top < 15) {
                labelYOffset = 0; 
            } else if (coord.top > 80) {
                labelYOffset = -100; 
            }

            label.style.transform = `translate(${labelXOffset}%, ${labelYOffset}%)`;

            mapArea.appendChild(label);
        });

        // 2. Set starting position
        spoonbillIcon.style.top = `${mapCoordinates[0].top}%`;
        spoonbillIcon.style.left = `${mapCoordinates[0].left}%`;
        document.getElementById(`map-dot-0`).classList.add('current');
    }

    // --- Function: Animate Spoonbill Icon ---
    function animateSpoonbill(nextIndex) {
        document.querySelectorAll('.map-dot').forEach(dot => dot.classList.remove('current'));

        const nextCoord = mapCoordinates[nextIndex];
        spoonbillIcon.style.top = `${nextCoord.top}%`;
        spoonbillIcon.style.left = `${nextCoord.left}%`;

        setTimeout(() => {
            const newCurrentDot = document.getElementById(`map-dot-${nextIndex}`);
            if (newCurrentDot) {
                newCurrentDot.classList.add('current');
            }
        }, 2000); 
    }
    
    // --- Function: Create Question Card HTML ---
    function createQuestionCard(data, index) {
        const card = document.createElement('div');
        card.className = `rpg-card ${index === 0 ? 'active' : ''}`;
        card.id = `q-card-${index}`;

        const labels = ['A', 'B', 'C'];
        const actionsHtml = data.actions.map((action, actionIndex) => `
            <button class="action-btn" data-correct="${action.correct ? 'true' : 'false'}" data-feedback="${action.feedback.replace(/"/g, '&quot;')}" data-index="${index}">
                <span class="choice-label">${labels[actionIndex]}</span>
                <span>${action.text}</span>
            </button>
        `).join('');

        card.innerHTML = `
            <h2>📍 ${data.stage}</h2>
            
            <div class="scenario-container">
                <div class="scenario-image">
                    <img src="${data.image}" alt="${data.stage} Scenario Image">
                </div>
                <div class="scenario-text">
                    <strong>Challenge:</strong> ${data.scenario}
                </div>
            </div>

            <p>💡 What will you do?</p>
            <div class="choices" id="choices-${index}">${actionsHtml}</div>
        `;
        return card;
    }

    // --- Function: Show Feedback Popup ---
    function showFeedbackPopup(isCorrect, feedbackText, index, isFinal = false) {
        popupScore.textContent = ''; 
        confirmBtn.className = 'popup-confirm-btn';

        if (isFinal) {
            // *** Final Result Logic ***
            const finalSuccess = knowledgePoints >= SUCCESS_SCORE;
            popupCard.className = finalSuccess ? 'popup-card final-success' : 'popup-card failure';
            popupIcon.innerHTML = finalSuccess ? '🎉' : '❌';
            popupTitle.textContent = finalSuccess ? 'Success! The Black-faced Spoonbills Migrated Safely!' : 'Mission Failed...';
            popupText.textContent = finalSuccess 
                ? 'Your efforts paid off! The Black-faced Spoonbills have safely arrived at Mai Po. Your environmental knowledge was key to their survival!'
                : 'The migration route is full of dangers, and the Black-faced Spoonbills could not reach safety. Please restart and learn the correct protective knowledge!';
            popupScore.textContent = `Final Migration Progress: ${knowledgePoints} / ${TOTAL_QUESTIONS}`;
            
            confirmBtn.textContent = 'Restart';
            confirmBtn.className = 'popup-confirm-btn final';
            confirmBtn.onclick = () => location.reload();

        } else {
            // *** Intermediate Feedback Logic ***
            if (isCorrect) {
                popupCard.className = 'popup-card success';
                popupIcon.innerHTML = '✅';
                popupTitle.textContent = 'Safe Success!';
            } else {
                popupCard.className = 'popup-card failure';
                popupIcon.innerHTML = '❌';
                popupTitle.textContent = 'Crisis Encountered!';
            }
            
            popupText.textContent = feedbackText;
            
            if (index === TOTAL_QUESTIONS - 1) {
                confirmBtn.textContent = 'View Final Result 🎉';
                confirmBtn.onclick = showResult; 
            } else {
                confirmBtn.textContent = 'Fly to the Next Stop ✈️';
                confirmBtn.onclick = nextStage;
            }

            if (isCorrect && index + 1 < TOTAL_QUESTIONS) {
                animateSpoonbill(index + 1);
            }
        }
        
        resultPopup.style.display = 'flex';
    }


    // --- Function: Submit Choice ---
    function submitChoice(index, isCorrect, feedbackText) {
        if (hasAnsweredCurrentQuestion) return; 
        hasAnsweredCurrentQuestion = true;
        
        const choicesDiv = document.getElementById(`choices-${index}`);
        choicesDiv.querySelectorAll('.action-btn').forEach(btn => btn.disabled = true);

        if (isCorrect) {
            knowledgePoints++;
            kpDisplay.textContent = knowledgePoints;
        } 
        
        showFeedbackPopup(isCorrect, feedbackText, index, false);
    }

    // --- Function: Move to Next Stage ---
    function nextStage() {
        resultPopup.style.display = 'none'; 
        document.getElementById(`q-card-${currentQuestionIndex}`).classList.remove('active');
        
        currentQuestionIndex++;
        hasAnsweredCurrentQuestion = false;

        if (currentQuestionIndex < TOTAL_QUESTIONS) {
            document.getElementById(`q-card-${currentQuestionIndex}`).classList.add('active');
            stageNameDisplay.textContent = extractStageName(gameData[currentQuestionIndex].stage);
            window.scrollTo(0, 0);
        } else {
            showResult(); 
        }
    }

    // --- Function: Show Final Result ---
    function showResult() {
        gameArea.style.display = 'none';
        document.querySelector('.left-panel').style.display = 'none';
        document.querySelector('.container').style.gridTemplateColumns = '1fr';
        document.querySelector('.right-panel').style.padding = '0';
        
        showFeedbackPopup(null, null, null, true);
    }

    function initializeGame() {
        initializeMap();

        gameData.forEach((data, index) => {
            const card = createQuestionCard(data, index);
            gameArea.appendChild(card);
            
            // Add event listeners for choices
            const choicesDiv = card.querySelector(`#choices-${index}`);
            if (choicesDiv) {
                choicesDiv.querySelectorAll('.action-btn').forEach(btn => {
                    btn.addEventListener('click', () => {
                        const isCorrect = btn.dataset.correct === 'true';
                        // Decode feedback text to handle HTML entities (like &quot;)
                        const feedbackText = new DOMParser().parseFromString(btn.dataset.feedback, 'text/html').body.textContent;
                        submitChoice(index, isCorrect, feedbackText);
                    });
                });
            }
        });
        
        document.getElementById('q-card-0').classList.add('active');
        stageNameDisplay.textContent = extractStageName(gameData[0].stage);
        
        // Update the total questions display in the status bar
        document.querySelector('#knowledge-points').nextElementSibling.textContent = ` / ${TOTAL_QUESTIONS}`;
    }

    // Start the game
    initializeGame();
</script>

</body>
</html>
