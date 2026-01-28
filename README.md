<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Memory Puzzle Game</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { display: flex; justify-content: center; align-items: center; min-height: 100vh; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); font-family: 'Arial', sans-serif; }
        .container { text-align: center; background: white; padding: 40px; border-radius: 20px; box-shadow: 0 10px 40px rgba(0,0,0,0.3); }
        h1 { color: #333; margin-bottom: 20px; font-size: 2.5em; }
        .stats { display: flex; justify-content: space-around; margin-bottom: 30px; font-size: 1.2em; }
        .stat { color: #667eea; font-weight: bold; }
        .game-board { display: grid; grid-template-columns: repeat(4, 1fr); gap: 15px; margin-bottom: 30px; max-width: 500px; margin-left: auto; margin-right: auto; }
        .card { width: 100px; height: 100px; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); border: none; border-radius: 10px; cursor: pointer; font-size: 2em; transition: all 0.3s ease; box-shadow: 0 5px 15px rgba(0,0,0,0.2); color: transparent; display: flex; align-items: center; justify-content: center; }
        .card:hover { transform: translateY(-5px); box-shadow: 0 8px 20px rgba(0,0,0,0.3); }
        .card.flipped { background: white; color: #333; border: 2px solid #667eea; }
        .card.matched { background: #4CAF50; color: white; cursor: default; }
        .card.matched:hover { transform: none; }
        .button-group { display: flex; gap: 15px; justify-content: center; }
        button { padding: 12px 30px; font-size: 1.1em; border: none; border-radius: 8px; cursor: pointer; font-weight: bold; transition: all 0.3s ease; }
        .reset-btn { background: #667eea; color: white; }
        .reset-btn:hover { background: #764ba2; transform: scale(1.05); }
        .win-message { display: none; position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%); background: white; padding: 40px; border-radius: 15px; text-align: center; box-shadow: 0 10px 50px rgba(0,0,0,0.4); z-index: 1000; }
        .win-message.show { display: block; animation: popIn 0.5s ease-out; }
        .win-message h2 { color: #4CAF50; font-size: 2.5em; margin-bottom: 20px; }
        .overlay { display: none; position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.5); z-index: 999; }
        .overlay.show { display: block; }
        @keyframes popIn { from { transform: translate(-50%, -50%) scale(0.5); opacity: 0; } to { transform: translate(-50%, -50%) scale(1); opacity: 1; } }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎮 Memory Puzzle Game</h1>
        <div class="stats">
            <div>Moves: <span class="stat" id="moves">0</span></div>
            <div>Matched: <span class="stat" id="matched">0</span>/8</div>
        </div>
        <div class="game-board" id="game-board"></div>
        <div class="button-group">
            <button class="reset-btn" onclick="initGame()">New Game</button>
        </div>
    </div>
    <div class="overlay" id="overlay"></div>
    <div class="win-message" id="win-message">
        <h2>🎉 You Won!</h2>
        <p id="final-stats"></p>
        <button class="reset-btn" onclick="initGame()">Play Again</button>
    </div>
    <script>
        const emojis = ['🍎','🍎','🍌','🍌','🍕','🍕','🎮','🎮','⚽','⚽','🌟','🌟','🚀','🚀','🎨','🎨'];
        let cards = [];
        let flipped = [];
        let matched = [];
        let moves = 0;
        function shuffleArray(array) {
            const arr = [...array];
            for (let i = arr.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [arr[i], arr[j]] = [arr[j], arr[i]];
            }
            return arr;
        }
        function initGame() {
            cards = shuffleArray(emojis);
            flipped = [];
            matched = [];
            moves = 0;
            document.getElementById('moves').textContent = '0';
            document.getElementById('matched').textContent = '0';
            document.getElementById('win-message').classList.remove('show');
            document.getElementById('overlay').classList.remove('show');
            renderBoard();
        }
        function renderBoard() {
            const board = document.getElementById('game-board');
            board.innerHTML = '';
            cards.forEach((emoji, index) => {
                const card = document.createElement('button');
                card.classList.add('card');
                if (matched.includes(index)) {
                    card.classList.add('matched');
                    card.textContent = emoji;
                } else if (flipped.includes(index)) {
                    card.classList.add('flipped');
                    card.textContent = emoji;
                } else {
                    card.textContent = '';
                }
                card.onclick = () => flipCard(index);
                board.appendChild(card);
            });
        }
        function flipCard(index) {
            if (flipped.includes(index) || matched.includes(index)) return;
            if (flipped.length >= 2) return;
            flipped.push(index);
            renderBoard();
            if (flipped.length === 2) {
                moves++;
                document.getElementById('moves').textContent = moves;
                setTimeout(checkMatch, 600);
            }
        }
        function checkMatch() {
            const [first, second] = flipped;
            if (cards[first] === cards[second]) {
                matched.push(first, second);
                document.getElementById('matched').textContent = matched.length / 2;
                flipped = [];
                renderBoard();
                if (matched.length === cards.length) showWinMessage();
            } else {
                flipped = [];
                renderBoard();
            }
        }
        function showWinMessage() {
            document.getElementById('final-stats').textContent = `You completed it in ${moves} moves!`;
            document.getElementById('win-message').classList.add('show');
            document.getElementById('overlay').classList.add('show');
        }
        initGame();
    </script>
</body>
</html>
