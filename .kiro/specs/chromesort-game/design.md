# ChromeSort - Technical Design Document

## Architecture Overview

The game is built as a single HTML file with embedded CSS and JavaScript, following a modular design pattern within the script section.

```
index.html
├── <head>
│   ├── Meta tags (viewport, charset, title)
│   └── <style> - All CSS embedded
├── <body>
│   ├── #menu-screen - Main menu container
│   ├── #levelselect-screen - Level grid container
│   ├── #game-screen - Game canvas and controls
│   └── #win-screen - Victory overlay
└── <script> - All JavaScript embedded
```

## Component Design

### 1. Game State Manager
Manages the core game state including tubes, selected tube, move history, and current level.

```javascript
const GameState = {
    tubes: [],           // Array of tube arrays (each tube holds color indices)
    selectedTube: -1,    // Index of currently selected tube (-1 = none)
    moveHistory: [],     // Stack of moves for undo functionality
    currentLevel: 1,     // Current level number
    moveCount: 0,        // Moves made this level
    isAnimating: false,  // Lock during animations
    gameWon: false       // Win state flag
};
```

### 2. Level Data Structure
Each level is defined as an array of tubes, where each tube is an array of color indices (0-9).

```javascript
const LEVELS = [
    // Level 1: Tutorial
    [[0,1,0,1], [1,0,1,0], [2,3,2,3], [3,2,3,2], [], []],
    // Level 2-10: Pre-designed...
];

const COLORS = [
    '#E74C3C', // 0: Red
    '#3498DB', // 1: Blue
    '#2ECC71', // 2: Green
    '#F1C40F', // 3: Yellow
    '#9B59B6', // 4: Purple
    '#E67E22', // 5: Orange
    '#FF69B4', // 6: Pink
    '#1ABC9C', // 7: Teal
    '#8B4513', // 8: Brown
    '#95A5A6'  // 9: Gray
];
```

### 3. Rendering System
Canvas-based rendering with separate draw functions for each component.

```javascript
// Rendering pipeline
function render() {
    clearCanvas();
    drawBackground();
    drawTubes();
    drawBalls();
    drawLiftedBall();  // If tube selected
    drawConfetti();     // If won
    drawUI();
}
```

### 4. Animation System
Frame-based animations using requestAnimationFrame.

```javascript
const Animation = {
    type: null,        // 'lift', 'drop', 'shake', 'confetti'
    progress: 0,       // 0 to 1
    duration: 0,       // ms
    startTime: 0,
    data: {}           // Animation-specific data
};
```

### 5. Sound System
Web Audio API for procedural sound generation.

```javascript
const SoundSystem = {
    context: null,     // AudioContext
    enabled: true,     // Sound toggle
    
    play(type) {
        // Types: 'click', 'drop', 'invalid', 'win', 'undo'
    }
};
```

### 6. Persistence Layer
localStorage wrapper for save/load operations.

```javascript
const Storage = {
    keys: {
        level: 'chromesort_level',
        best: 'chromesort_best',
        sound: 'chromesort_sound',
        streak: 'chromesort_daily_streak',
        lastPlayed: 'chromesort_last_played'
    },
    save(key, value) { /*...*/ },
    load(key, defaultValue) { /*...*/ }
};
```

## Screen Flow

```
[Main Menu] ─── Play ───> [Level Select]
     │                         │
     │                    Select Level
     │                         │
     │                         v
     │                   [Game Screen]
     │                         │
     │                       Win
     │                         │
     │                         v
     │                   [Win Screen]
     │                         │
     │                    Next Level
     │                         │
     └──────── Back ──────────┘
```

## Layout Calculations

### Tube Positioning
```javascript
function calculateLayout(tubeCount) {
    const maxWidth = Math.min(window.innerWidth, 420);
    const tubeWidth = 50;
    const tubeHeight = 180;
    const ballRadius = 18;
    const spacing = 12;
    
    // Split tubes into 2 rows
    const topRow = Math.ceil(tubeCount / 2);
    const bottomRow = tubeCount - topRow;
    
    // Calculate positions for centering
    // ...
}
```

### Ball Positioning within Tubes
```javascript
function getBallPosition(tubeIndex, ballIndex) {
    const tube = tubePositions[tubeIndex];
    const y = tube.bottom - (ballIndex * ballSpacing) - ballRadius;
    const x = tube.centerX;
    return { x, y };
}
```

## Input Handling

### Touch/Click Event Flow
1. User touches/clicks screen
2. Convert screen coordinates to canvas coordinates
3. Detect which tube was hit (if any)
4. If no tube selected → select this tube (if not empty)
5. If tube selected → attempt move to this tube
6. If same tube → deselect

```javascript
function handleInput(x, y) {
    if (GameState.isAnimating || GameState.gameWon) return;
    
    const tubeIndex = getTubeAtPosition(x, y);
    if (tubeIndex === -1) return;
    
    if (GameState.selectedTube === -1) {
        selectTube(tubeIndex);
    } else if (GameState.selectedTube === tubeIndex) {
        deselectTube();
    } else {
        attemptMove(GameState.selectedTube, tubeIndex);
    }
}
```

## Move Validation Logic

```javascript
function isValidMove(fromTube, toTube) {
    if (fromTube.length === 0) return false;  // Can't move from empty
    if (toTube.length >= 4) return false;      // Destination full
    if (toTube.length === 0) return true;      // Can move to empty
    
    const fromBall = fromTube[fromTube.length - 1];
    const toBall = toTube[toTube.length - 1];
    return fromBall === toBall;                // Colors must match
}
```

## Win Detection

```javascript
function checkWin() {
    for (const tube of GameState.tubes) {
        if (tube.length === 0) continue;       // Empty is OK
        if (tube.length !== 4) return false;   // Must be full
        const color = tube[0];
        if (!tube.every(ball => ball === color)) return false;
    }
    return true;
}
```

## Star Rating Calculation

```javascript
// Optimal moves stored per level (can be computed or estimated)
const OPTIMAL_MOVES = [8, 12, 15, 18, 20, 24, 28, 30, 35, 40];

function calculateStars(level, moves) {
    const optimal = OPTIMAL_MOVES[level - 1] || 40;
    if (moves <= optimal * 1.2) return 3;
    if (moves <= optimal * 2) return 2;
    return 1;
}
```

## Hint System

Simple greedy hint: Find a valid move that results in the most "progress" (balls of same color together).

```javascript
function findHint() {
    let bestMove = null;
    let bestScore = -1;
    
    for (let from = 0; from < tubes.length; from++) {
        for (let to = 0; to < tubes.length; to++) {
            if (from === to) continue;
            if (isValidMove(tubes[from], tubes[to])) {
                const score = evaluateMove(from, to);
                if (score > bestScore) {
                    bestScore = score;
                    bestMove = { from, to };
                }
            }
        }
    }
    return bestMove;
}
```

## Responsive Design Strategy

1. CSS viewport meta tag ensures proper mobile scaling
2. Canvas dimensions calculated based on window size
3. Touch targets minimum 44px
4. Re-layout on resize event
5. Portrait-only orientation

## Dependencies

- None (pure HTML/CSS/JS)
- No external libraries
- No CDN links
- Fully offline-capable
