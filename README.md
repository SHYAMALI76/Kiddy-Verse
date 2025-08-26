# Kiddy-Verse
A fun and interactive learning app for kids, offering games, stories, and activities that make education engaging and entertaining.



<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KiddyVerse - Preschool Learning</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            color: #fff;
            min-height: 100vh;
            overflow-x: hidden;
            padding: 20px;
        }

        .container {
            max-width: 500px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            text-align: center;
            margin-bottom: 30px;
            padding: 15px;
            border-radius: 20px;
            background: rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.2);
        }

        h1 {
            font-size: 2.2rem;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        .subtitle {
            font-size: 1.2rem;
            opacity: 0.9;
        }

        .games-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 20px;
            margin-bottom: 30px;
        }

        .game-card {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 20px;
            text-align: center;
            cursor: pointer;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .game-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 12px 40px rgba(0, 0, 0, 0.2);
            background: rgba(255, 255, 255, 0.25);
        }

        .game-icon {
            font-size: 2.5rem;
            margin-bottom: 15px;
            height: 70px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .game-title {
            font-size: 1.1rem;
            font-weight: 600;
            margin-bottom: 5px;
        }

        .game-desc {
            font-size: 0.85rem;
            opacity: 0.8;
        }

        .activity-section {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 20px;
            margin-bottom: 30px;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .section-title {
            font-size: 1.5rem;
            margin-bottom: 15px;
            text-align: center;
        }

        .alphabet-game {
            display: flex;
            flex-direction: column;
            align-items: center;
        }

        .alphabet-display {
            font-size: 5rem;
            font-weight: bold;
            margin: 15px 0;
            text-shadow: 3px 3px 6px rgba(0, 0, 0, 0.3);
            transition: transform 0.3s ease;
            height: 100px;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .letter-example {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
            margin: 15px 0;
            flex-wrap: wrap;
        }

        .example-image {
            width: 80px;
            height: 80px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
        }

        .example-text {
            font-size: 1.5rem;
            font-weight: 600;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.3);
        }

        .alphabet-controls {
            display: flex;
            gap: 15px;
            margin-top: 15px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .btn {
            padding: 12px 25px;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
        }

        .btn-primary {
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
            color: #7c5295;
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.3);
            color: white;
            backdrop-filter: blur(10px);
        }

        .btn-sound {
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            color: #2575fc;
            padding: 15px 30px;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
        }

        .btn:active {
            transform: translateY(0);
        }

        .progress-section {
            background: rgba(255, 255, 255, 0.15);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 20px;
            text-align: center;
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .progress-bar {
            height: 20px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 10px;
            overflow: hidden;
            margin: 15px 0;
        }

        .progress-fill {
            height: 100%;
            width: 65%;
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            border-radius: 10px;
            transition: width 0.5s ease;
        }

        .stars {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 10px;
        }

        .star {
            color: #ffd700;
            font-size: 1.8rem;
            text-shadow: 0 0 8px rgba(255, 215, 0, 0.5);
        }

        footer {
            text-align: center;
            margin-top: 30px;
            opacity: 0.7;
            font-size: 0.9rem;
        }

        /* Animation for alphabet display */
        @keyframes bounce {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }

        .bounce {
            animation: bounce 0.5s ease;
        }

        /* Ad container styling */
        .ad-container {
            display: flex;
            justify-content: center;
            margin: 20px 0;
            padding: 10px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            min-height: 90px;
        }

        .ad-label {
            text-align: center;
            font-size: 0.8rem;
            opacity: 0.7;
            margin-bottom: 5px;
        }

        /* Responsive adjustments */
        @media (max-width: 500px) {
            .games-grid {
                grid-template-columns: 1fr;
            }
            
            h1 {
                font-size: 1.8rem;
            }
            
            .alphabet-display {
                font-size: 4rem;
            }
            
            .example-image {
                width: 60px;
                height: 60px;
                font-size: 2rem;
            }
            
            .example-text {
                font-size: 1.2rem;
            }
            
            .btn {
                padding: 10px 20px;
                font-size: 0.9rem;
            }
        }
        
        /* Audio player styling */
        .audio-player {
            display: none;
        }
        
        .volume-control {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            margin-top: 15px;
        }
        
        .volume-slider {
            width: 100px;
            -webkit-appearance: none;
            height: 8px;
            border-radius: 5px;
            background: rgba(255, 255, 255, 0.2);
            outline: none;
        }
        
        .volume-slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: #43e97b;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>KiddyVerse</h1>
            <p class="subtitle">Futuristic Preschool Learning Adventures</p>
        </header>

        <!-- Ad Banner -->
        <div class="ad-label">Advertisement</div>
        <div class="ad-container">
            <script type="text/javascript">
                atOptions = {
                    'key' : 'e83febde700aae88d48712803527badb',
                    'format' : 'iframe',
                    'height' : 50,
                    'width' : 320,
                    'params' : {}
                };
            </script>
            <script type="text/javascript" src="//www.highperformanceformat.com/e83febde700aae88d48712803527badb/invoke.js"></script>
        </div>

        <div class="games-grid">
            <div class="game-card" onclick="playGame('alphabet')">
                <div class="game-icon">
                    <i class="fas fa-font"></i>
                </div>
                <h3 class="game-title">Alphabet Adventure</h3>
                <p class="game-desc">Learn ABCs with fun games</p>
            </div>

            <div class="game-card" onclick="playGame('numbers')">
                <div class="game-icon">
                    <i class="fas fa-calculator"></i>
                </div>
                <h3 class="game-title">Number Galaxy</h3>
                <p class="game-desc">Count with friendly aliens</p>
            </div>

            <div class="game-card" onclick="playGame('shapes')">
                <div class="game-icon">
                    <i class="fas fa-shapes"></i>
                </div>
                <h3 class="game-title">Shape Universe</h3>
                <p class="game-desc">Discover shapes around us</p>
            </div>

            <div class="game-card" onclick="playGame('colors')">
                <div class="game-icon">
                    <i class="fas fa-palette"></i>
                </div>
                <h3 class="game-title">Color Lab</h3>
                <p class="game-desc">Mix and match colors</p>
            </div>
        </div>

        <div class="activity-section">
            <h2 class="section-title">Alphabet Adventure</h2>
            <div class="alphabet-game">
                <div class="alphabet-display" id="letterDisplay">A</div>
                
                <div class="letter-example">
                    <div class="example-image">
                        <i class="fas fa-apple-alt" id="exampleIcon"></i>
                    </div>
                    <div class="example-text" id="exampleText">A for Apple</div>
                </div>
                
                <p>Press the buttons to learn letters and sounds!</p>
                <div class="alphabet-controls">
                    <button class="btn btn-primary" onclick="prevLetter()">
                        <i class="fas fa-arrow-left"></i> Prev
                    </button>
                    <button class="btn btn-sound" onclick="playSound()">
                        <i class="fas fa-volume-up"></i> Play Sound
                    </button>
                    <button class="btn btn-primary" onclick="nextLetter()">
                        Next <i class="fas fa-arrow-right"></i>
                    </button>
                </div>
                
                <div class="volume-control">
                    <i class="fas fa-volume-up"></i>
                    <input type="range" min="0" max="1" step="0.1" value="0.7" class="volume-slider" id="volumeSlider">
                    <i class="fas fa-volume-down"></i>
                </div>
            </div>
        </div>

        <div class="progress-section">
            <h2 class="section-title">Learning Progress</h2>
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill"></div>
            </div>
            <p>You've completed 65% of your learning journey!</p>
            <div class="stars">
                <i class="fas fa-star star"></i>
                <i class="fas fa-star star"></i>
                <i class="fas fa-star star"></i>
                <i class="fas fa-star star"></i>
                <i class="fas fa-star-half-alt star"></i>
            </div>
        </div>

        <footer>
            <p>© 2023 KiddyVerse Preschool Learning Games</p>
        </footer>
    </div>

    <!-- Hidden audio element for playing sounds -->
    <audio id="letterSound" class="audio-player"></audio>

    <script>
        // Alphabet learning game with examples
        const alphabet = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ';
        const examples = [
            {letter: 'A', word: 'Apple', icon: 'apple-alt', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'B', word: 'Ball', icon: 'basketball-ball', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'C', word: 'Cat', icon: 'cat', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'D', word: 'Dog', icon: 'dog', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'E', word: 'Elephant', icon: 'elephant', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'F', word: 'Fish', icon: 'fish', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'G', word: 'Giraffe', icon: 'giraffe', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'H', word: 'House', icon: 'house', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'I', word: 'Ice Cream', icon: 'ice-cream', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'J', word: 'Jug', icon: 'jug', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'K', word: 'Kite', icon: 'kite', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'L', word: 'Lion', icon: 'lion', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'M', word: 'Monkey', icon: 'monkey', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'N', word: 'Nest', icon: 'nest', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'O', word: 'Orange', icon: 'orange', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'P', word: 'Pencil', icon: 'pencil', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'Q', word: 'Queen', icon: 'crown', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'R', word: 'Rabbit', icon: 'rabbit', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'S', word: 'Sun', icon: 'sun', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'T', word: 'Tree', icon: 'tree', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'U', word: 'Umbrella', icon: 'umbrella', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'V', word: 'Van', icon: 'van', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'W', word: 'Watch', icon: 'clock', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'X', word: 'Xylophone', icon: 'music', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'Y', word: 'Yacht', icon: 'ship', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'},
            {letter: 'Z', word: 'Zebra', icon: 'zebra', sound: 'https://assets.mixkit.co/sfx/preview/mixkit-bubble-pop-up-alert-notification-2357.mp3'}
        ];
        
        let currentIndex = 0;
        const letterDisplay = document.getElementById('letterDisplay');
        const exampleText = document.getElementById('exampleText');
        const exampleIcon = document.getElementById('exampleIcon');
        const progressFill = document.getElementById('progressFill');
        const letterSound = document.getElementById('letterSound');
        const volumeSlider = document.getElementById('volumeSlider');
        
        // Set up volume control
        volumeSlider.addEventListener('input', function() {
            letterSound.volume = this.value;
        });
        
        function updateLetter() {
            const currentExample = examples[currentIndex];
            letterDisplay.textContent = currentExample.letter;
            exampleText.textContent = `${currentExample.letter} for ${currentExample.word}`;
            exampleIcon.className = `fas fa-${currentExample.icon}`;
            
            letterDisplay.classList.add('bounce');
            setTimeout(() => {
                letterDisplay.classList.remove('bounce');
            }, 500);
            
            // Update progress
            const progress = ((currentIndex + 1) / alphabet.length) * 100;
            progressFill.style.width = `${progress}%`;
        }
        
        function nextLetter() {
            currentIndex = (currentIndex + 1) % alphabet.length;
            updateLetter();
        }
        
        function prevLetter() {
            currentIndex = (currentIndex - 1 + alphabet.length) % alphabet.length;
            updateLetter();
        }
        
        function playSound() {
            const currentExample = examples[currentIndex];
            
            // Play the sound for the current letter
            letterSound.src = currentExample.sound;
            letterSound.play();
            
            // Visual feedback
            letterDisplay.style.color = getRandomColor();
        }
        
        function getRandomColor() {
            const colors = ['#FF9AA2', '#FFB7B2', '#FFDAC1', '#E2F0CB', '#B5EAD7', '#C7CEEA', '#F8B195', '#F67280'];
            return colors[Math.floor(Math.random() * colors.length)];
        }
        
        function playGame(game) {
            alert(`Starting ${game} game! In a full version, this would launch a complete learning game.`);
        }
        
        // Initialize
        updateLetter();
    </script>
</body>
</html>
