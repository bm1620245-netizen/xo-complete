<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>لعبة XO المتكاملة</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #1a2a6c, #b21f1f, #fdbb2d);
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 20px;
            color: #fff;
            text-align: center;
        }
        
        .container {
            background-color: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            text-align: center;
            max-width: 500px;
            width: 100%;
        }
        
        h1 {
            font-size: 2.5rem;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
            color: #ffdd59;
        }
        
        .status {
            font-size: 1.5rem;
            margin: 15px 0;
            padding: 10px;
            background-color: rgba(255, 255, 255, 0.2);
            border-radius: 10px;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 10px;
        }
        
        .player-icon {
            font-size: 1.8rem;
        }
        
        .board {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            grid-gap: 10px;
            margin: 20px auto;
            max-width: 300px;
        }
        
        .cell {
            background-color: rgba(255, 255, 255, 0.15);
            border-radius: 10px;
            height: 100px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 3rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
        }
        
        .cell:hover {
            background-color: rgba(255, 255, 255, 0.25);
            transform: scale(1.03);
        }
        
        .cell.x {
            color: #ff6b6b;
            text-shadow: 0 0 10px rgba(255, 107, 107, 0.5);
        }
        
        .cell.o {
            color: #48dbfb;
            text-shadow: 0 0 10px rgba(72, 219, 251, 0.5);
        }
        
        .controls {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
            flex-wrap: wrap;
        }
        
        button {
            padding: 12px 25px;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            background-color: #fff;
            color: #1a2a6c;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        
        button:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
        }
        
        button:active {
            transform: translateY(0);
        }
        
        .score-board {
            display: flex;
            justify-content: space-around;
            width: 100%;
            margin-top: 20px;
            background-color: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
        }
        
        .score {
            text-align: center;
            flex: 1;
        }
        
        .score-title {
            font-size: 1.2rem;
            margin-bottom: 5px;
        }
        
        .score-value {
            font-size: 1.8rem;
            font-weight: bold;
        }
        
        .score.x .score-value {
            color: #ff6b6b;
        }
        
        .score.o .score-value {
            color: #48dbfb;
        }
        
        .score.draw .score-value {
            color: #feca57;
        }
        
        .win {
            background-color: rgba(46, 213, 115, 0.3);
            animation: pulse 0.5s infinite alternate;
        }
        
        @keyframes pulse {
            from { transform: scale(1); }
            to { transform: scale(1.05); }
        }
        
        .timer {
            margin-top: 15px;
            font-size: 1.2rem;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 10px;
        }
        
        .game-mode {
            margin: 15px 0;
            display: flex;
            justify-content: center;
            gap: 15px;
        }
        
        .mode-btn {
            padding: 8px 16px;
            background-color: rgba(255, 255, 255, 0.2);
            color: white;
            border: 2px solid transparent;
        }
        
        .mode-btn.active {
            background-color: rgba(255, 255, 255, 0.4);
            border: 2px solid #ffdd59;
            color: #ffdd59;
        }
        
        .difficulty {
            margin: 15px 0;
            display: flex;
            justify-content: center;
            gap: 10px;
        }
        
        .difficulty-btn {
            padding: 8px 16px;
            background-color: rgba(255, 255, 255, 0.2);
            color: white;
            border: 2px solid transparent;
        }
        
        .difficulty-btn.active {
            background-color: rgba(255, 255, 255, 0.4);
            border: 2px solid #ffdd59;
            color: #ffdd59;
        }
        
        .symbol-selection {
            margin: 15px 0;
            display: flex;
            justify-content: center;
            gap: 15px;
        }
        
        .symbol-btn {
            padding: 10px 20px;
            background-color: rgba(255, 255, 255, 0.2);
            color: white;
            border: 2px solid transparent;
            font-size: 1.5rem;
            border-radius: 10px;
        }
        
        .symbol-btn.active {
            background-color: rgba(255, 255, 255, 0.4);
            border: 2px solid #ffdd59;
            color: #ffdd59;
        }
        
        .history {
            margin-top: 20px;
            background-color: rgba(255, 255, 255, 0.1);
            padding: 15px;
            border-radius: 10px;
            max-height: 150px;
            overflow-y: auto;
        }
        
        .history-title {
            margin-bottom: 10px;
            color: #ffdd59;
        }
        
        .history-item {
            padding: 5px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        @media (max-width: 480px) {
            .container {
                padding: 15px;
            }
            
            h1 {
                font-size: 2rem;
            }
            
            .cell {
                height: 80px;
                font-size: 2.5rem;
            }
            
            .controls {
                flex-direction: column;
                align-items: center;
            }
            
            button {
                width: 100%;
                justify-content: center;
            }
        }
        
        .confetti {
            position: absolute;
            width: 10px;
            height: 10px;
            background-color: #feca57;
            opacity: 0;
        }
        
        @keyframes confettiFall {
            0% { transform: translateY(0) rotate(0); opacity: 1; }
            100% { transform: translateY(100vh) rotate(720deg); opacity: 0; }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1><i class="fas fa-gamepad"></i> لعبة XO المتكاملة</h1>
        
        <div class="game-mode">
            <button class="mode-btn active" id="two-players">لاعبين</button>
            <button class="mode-btn" id="vs-computer">ضد الكمبيوتر</button>
        </div>
        
        <div class="symbol-selection">
            <button class="symbol-btn active" id="choose-x">❌</button>
            <button class="symbol-btn" id="choose-o">⭕</button>
        </div>
        
        <div class="difficulty" id="difficulty-container">
            <button class="difficulty-btn" data-difficulty="easy">سهل</button>
            <button class="difficulty-btn active" data-difficulty="medium">متوسط</button>
            <button class="difficulty-btn" data-difficulty="hard">صعب</button>
        </div>
        
        <div class="status" id="status">
            <span class="player-icon">❌</span>
            <span>دور لاعب: X</span>
        </div>
        
        <div class="board" id="board">
            <div class="cell" data-cell-index="0"></div>
            <div class="cell" data-cell-index="1"></div>
            <div class="cell" data-cell-index="2"></div>
            <div class="cell" data-cell-index="3"></div>
            <div class="cell" data-cell-index="4"></div>
            <div class="cell" data-cell-index="5"></div>
            <div class="cell" data-cell-index="6"></div>
            <div class="cell" data-cell-index="7"></div>
            <div class="cell" data-cell-index="8"></div>
        </div>
        
        <div class="timer">
            <i class="fas fa-clock"></i>
            <span id="timer">00:00</span>
        </div>
        
        <div class="score-board">
            <div class="score x">
                <div class="score-title">X</div>
                <div class="score-value" id="score-x">0</div>
            </div>
            <div class="score draw">
                <div class="score-title">تعادل</div>
                <div class="score-value" id="score-draw">0</div>
            </div>
            <div class="score o">
                <div class="score-title">O</div>
                <div class="score-value" id="score-o">0</div>
            </div>
        </div>
        
        <div class="controls">
            <button id="restart"><i class="fas fa-redo"></i> لعب مرة أخرى</button>
            <button id="new-game"><i class="fas fa-plus-circle"></i> لعبة جديدة</button>
        </div>
        
        <div class="history">
            <div class="history-title">سجل المباريات</div>
            <div id="history-list"></div>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // عناصر DOM
            const statusDisplay = document.getElementById('status');
            const playerIcon = document.querySelector('.player-icon');
            const cells = document.querySelectorAll('.cell');
            const restartBtn = document.getElementById('restart');
            const newGameBtn = document.getElementById('new-game');
            const scoreX = document.getElementById('score-x');
            const scoreO = document.getElementById('score-o');
            const scoreDraw = document.getElementById('score-draw');
            const timerDisplay = document.getElementById('timer');
            const twoPlayersBtn = document.getElementById('two-players');
            const vsComputerBtn = document.getElementById('vs-computer');
            const difficultyContainer = document.getElementById('difficulty-container');
            const difficultyBtns = document.querySelectorAll('.difficulty-btn');
            const historyList = document.getElementById('history-list');
            const chooseXBtn = document.getElementById('choose-x');
            const chooseOBtn = document.getElementById('choose-o');
            
            // متغيرات اللعبة
            let gameActive = true;
            let currentPlayer = 'X';
            let playerSymbol = 'X'; // الرمز الذي اختاره اللاعب
            let gameState = ['', '', '', '', '', '', '', '', ''];
            let scores = { X: 0, O: 0, draw: 0 };
            let gameHistory = [];
            let gameMode = 'two-players';
            let difficulty = 'medium';
            let gameStartTime;
            let timerInterval;
            
            // patterns الفوز
            const winningConditions = [
                [0, 1, 2], [3, 4, 5], [6, 7, 8], // صفوف
                [0, 3, 6], [1, 4, 7], [2, 5, 8], // أعمدة
                [0, 4, 8], [2, 4, 6]             // أقطار
            ];
            
            // تهيئة اللعبة
            initGame();
            
            function initGame() {
                clearInterval(timerInterval);
                gameStartTime = new Date();
                startTimer();
                
                // إضافة event listeners
                cells.forEach(cell => cell.addEventListener('click', handleCellClick));
                restartBtn.addEventListener('click', restartGame);
                newGameBtn.addEventListener('click', newGame);
                twoPlayersBtn.addEventListener('click', () => setGameMode('two-players'));
                vsComputerBtn.addEventListener('click', () => setGameMode('vs-computer'));
                chooseXBtn.addEventListener('click', () => setPlayerSymbol('X'));
                chooseOBtn.addEventListener('click', () => setPlayerSymbol('O'));
                
                difficultyBtns.forEach(btn => {
                    btn.addEventListener('click', function() {
                        setDifficulty(this.dataset.difficulty);
                    });
                });
                
                // تحديث حالة اللعبة
                updateStatus();
            }
            
            function setPlayerSymbol(symbol) {
                playerSymbol = symbol;
                
                // تحديث واجهة اختيار الرمز
                if (symbol === 'X') {
                    chooseXBtn.classList.add('active');
                    chooseOBtn.classList.remove('active');
                } else {
                    chooseXBtn.classList.remove('active');
                    chooseOBtn.classList.add('active');
                }
                
                restartGame();
            }
            
            function setGameMode(mode) {
                gameMode = mode;
                
                // تحديث واجهة وضع اللعبة
                if (mode === 'two-players') {
                    twoPlayersBtn.classList.add('active');
                    vsComputerBtn.classList.remove('active');
                    difficultyContainer.style.display = 'none';
                } else {
                    twoPlayersBtn.classList.remove('active');
                    vsComputerBtn.classList.add('active');
                    difficultyContainer.style.display = 'flex';
                    
                    // إذا كان الوضع ضد الكمبيوتر وكان اللاعب قد اختار O، يبدأ الكمبيوتر
                    if (playerSymbol === 'O' && gameActive) {
                        setTimeout(() => {
                            computerMove();
                        }, 500);
                    }
                }
                
                restartGame();
            }
            
            function setDifficulty(level) {
                difficulty = level;
                
                // تحديث واجهة مستوى الصعوبة
                difficultyBtns.forEach(btn => {
                    if (btn.dataset.difficulty === level) {
                        btn.classList.add('active');
                    } else {
                        btn.classList.remove('active');
                    }
                });
            }
            
            function startTimer() {
                clearInterval(timerInterval);
                timerInterval = setInterval(() => {
                    const now = new Date();
                    const elapsedTime = new Date(now - gameStartTime);
                    const minutes = elapsedTime.getMinutes().toString().padStart(2, '0');
                    const seconds = elapsedTime.getSeconds().toString().padStart(2, '0');
                    timerDisplay.textContent = `${minutes}:${seconds}`;
                }, 1000);
            }
            
            function handleCellClick(clickedCellEvent) {
                const clickedCell = clickedCellEvent.target;
                const clickedCellIndex = parseInt(clickedCell.getAttribute('data-cell-index'));
                
                // التحقق إذا كانت الخلية مشغولة أو اللعبة غير نشطة
                if (gameState[clickedCellIndex] !== '' || !gameActive) return;
                
                // تحديث حالة اللعبة والخلايا
                gameState[clickedCellIndex] = currentPlayer;
                clickedCell.innerHTML = currentPlayer;
                clickedCell.classList.add(currentPlayer.toLowerCase());
                
                // التحقق من الفوز
                checkResult();
                
                // إذا كان الوضع ضد الكمبيوتر وكانت اللعبة لا تزال نشطة
                if (gameMode === 'vs-computer' && gameActive) {
                    setTimeout(() => {
                        computerMove();
                    }, 500);
                }
            }
            
            function computerMove() {
                let move = -1;
                
                // استراتيجية الكمبيوتر حسب مستوى الصعوبة
                if (difficulty === 'easy') {
                    move = getRandomMove();
                } else if (difficulty === 'medium') {
                    // 50% فرصة للتحرك الذكي و50% للتحرك العشوائي
                    move = Math.random() < 0.5 ? getSmartMove() : getRandomMove();
                } else {
                    move = getSmartMove();
                }
                
                if (move !== -1) {
                    // تحديث حالة اللعبة والخلايا
                    gameState[move] = currentPlayer;
                    const cell = document.querySelector(`[data-cell-index="${move}"]`);
                    cell.innerHTML = currentPlayer;
                    cell.classList.add(currentPlayer.toLowerCase());
                    
                    // التحقق من الفوز
                    checkResult();
                }
            }
            
            function getRandomMove() {
                // الحصول على قائمة بالخلايا الفارغة
                const availableMoves = [];
                for (let i = 0; i < gameState.length; i++) {
                    if (gameState[i] === '') {
                        availableMoves.push(i);
                    }
                }
                
                // اختيار حركة عشوائية من الخلايا المتاحة
                if (availableMoves.length > 0) {
                    return availableMoves[Math.floor(Math.random() * availableMoves.length)];
                }
                
                return -1;
            }
            
            function getSmartMove() {
                // 1. التحقق إذا كان يمكن الفوز في هذه الحركة
                for (let i = 0; i < gameState.length; i++) {
                    if (gameState[i] === '') {
                        gameState[i] = currentPlayer;
                        if (checkWin(currentPlayer)) {
                            gameState[i] = '';
                            return i;
                        }
                        gameState[i] = '';
                    }
                }
                
                // 2. التحقق إذا كان الخصم يمكنه الفوز في الحركة التالية ومنعه
                const opponent = currentPlayer === 'X' ? 'O' : 'X';
                for (let i = 0; i < gameState.length; i++) {
                    if (gameState[i] === '') {
                        gameState[i] = opponent;
                        if (checkWin(opponent)) {
                            gameState[i] = '';
                            return i;
                        }
                        gameState[i] = '';
                    }
                }
                
                // 3. اختيار مركز اللوحة إذا كان متاحًا
                if (gameState[4] === '') return 4;
                
                // 4. اختيار زاوية عشوائية إذا كانت متاحة
                const corners = [0, 2, 6, 8];
                const availableCorners = corners.filter(i => gameState[i] === '');
                if (availableCorners.length > 0) {
                    return availableCorners[Math.floor(Math.random() * availableCorners.length)];
                }
                
                // 5. اختيار حركة عشوائية
                return getRandomMove();
            }
            
            function checkWin(player) {
                for (let i = 0; i < winningConditions.length; i++) {
                    const [a, b, c] = winningConditions[i];
                    if (gameState[a] === player && gameState[b] === player && gameState[c] === player) {
                        return true;
                    }
                }
                return false;
            }
            
            function checkResult() {
                // التحقق من الفوز
                if (checkWin(currentPlayer)) {
                    gameActive = false;
                    statusDisplay.innerHTML = `<span class="player-icon">${currentPlayer === 'X' ? '❌' : '⭕'}</span> فاز لاعب ${currentPlayer}!`;
                    
                    // تحديث النتيجة
                    scores[currentPlayer]++;
                    updateScores();
                    
                    // إضافة إلى سجل المباريات
                    addToHistory(`فاز ${currentPlayer}`);
                    
                    // إظهار تأثير الفوز
                    highlightWinningCells();
                    createConfetti();
                    
                    return;
                }
                
                // التحقق من التعادل
                let roundDraw = !gameState.includes('');
                if (roundDraw) {
                    gameActive = false;
                    statusDisplay.innerHTML = `<span class="player-icon">🤝</span> تعادل!`;
                    
                    // تحديث نتيجة التعادل
                    scores.draw++;
                    updateScores();
                    
                    // إضافة إلى سجل المباريات
                    addToHistory('تعادل');
                    
                    return;
                }
                
                // تغيير اللاعب
                currentPlayer = currentPlayer === 'X' ? 'O' : 'X';
                updateStatus();
            }
            
            function updateStatus() {
                statusDisplay.innerHTML = `<span class="player-icon">${currentPlayer === 'X' ? '❌' : '⭕'}</span> دور لاعب: ${currentPlayer}`;
            }
            
            function updateScores() {
                scoreX.textContent = scores.X;
                scoreO.textContent = scores.O;
                scoreDraw.textContent = scores.draw;
            }
            
            function addToHistory(result) {
                const now = new Date();
                const timeString = now.toLocaleTimeString();
                const historyItem = `${timeString}: ${result}`;
                gameHistory.push(historyItem);
                
                // تحديث قائمة السجل
                historyList.innerHTML = '';
                gameHistory.slice().reverse().forEach(item => {
                    const div = document.createElement('div');
                    div.className = 'history-item';
                    div.textContent = item;
                    historyList.appendChild(div);
                });
            }
            
            function highlightWinningCells() {
                for (let i = 0; i < winningConditions.length; i++) {
                    const [a, b, c] = winningConditions[i];
                    if (gameState[a] === currentPlayer && gameState[b] === currentPlayer && gameState[c] === currentPlayer) {
                        document.querySelector(`[data-cell-index="${a}"]`).classList.add('win');
                        document.querySelector(`[data-cell-index="${b}"]`).classList.add('win');
                        document.querySelector(`[data-cell-index="${c}"]`).classList.add('win');
                        break;
                    }
                }
            }
            
            function createConfetti() {
                for (let i = 0; i < 50; i++) {
                    const confetti = document.createElement('div');
                    confetti.className = 'confetti';
                    confetti.style.left = Math.random() * 100 + 'vw';
                    confetti.style.backgroundColor = ['#ff6b6b', '#48dbfb', '#feca57', '#1dd1a1'][Math.floor(Math.random() * 4)];
                    confetti.style.animation = `confettiFall ${Math.random() * 3 + 2}s linear forwards`;
                    document.body.appendChild(confetti);
                    
                    // إزالة العنصر بعد انتهاء الرسوم المتحركة
                    setTimeout(() => {
                        confetti.remove();
                    }, 5000);
                }
            }
            
            function restartGame() {
                clearInterval(timerInterval);
                gameActive = true;
                currentPlayer = 'X';
                gameState = ['', '', '', '', '', '', '', '', ''];
                
                cells.forEach(cell => {
                    cell.innerHTML = '';
                    cell.classList.remove('x', 'o', 'win');
                });
                
                gameStartTime = new Date();
                startTimer();
                updateStatus();
                
                // إذا كان الوضع ضد الكمبيوتر واختار اللاعب O، يبدأ الكمبيوتر
                if (gameMode === 'vs-computer' && playerSymbol === 'O') {
                    setTimeout(() => {
                        computerMove();
                    }, 500);
                }
            }
            
            function newGame() {
                scores = { X: 0, O: 0, draw: 0 };
                updateScores();
                gameHistory = [];
                historyList.innerHTML = '';
                restartGame();
            }
        });
    </script>
</body>
</html>
