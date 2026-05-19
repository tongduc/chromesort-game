# ChromeSort - Implementation Tasks

## Task 1: Create HTML Structure and CSS Styles
- [ ] Create index.html with proper meta tags and viewport settings
- [ ] Add embedded CSS with all styles for screens, buttons, and game elements
- [ ] Define CSS for main-menu, level-select, game-screen, and win-screen containers
- [ ] Add CSS animations for shake effect and button interactions
- [ ] Implement responsive layout rules

## Task 2: Implement Core Game Engine
- [ ] Define COLORS array with 10 game colors and their hex values
- [ ] Define LEVELS array with all 10 pre-designed level configurations
- [ ] Create GameState object to track tubes, selection, moves, and win state
- [ ] Implement tube selection logic (select, deselect)
- [ ] Implement move validation (isValidMove function)
- [ ] Implement move execution with move history tracking
- [ ] Implement win detection algorithm
- [ ] Implement undo functionality

## Task 3: Implement Canvas Rendering
- [ ] Set up canvas element and context
- [ ] Implement layout calculation for tube positioning (2-row layout)
- [ ] Implement tube drawing with rounded rectangles and borders
- [ ] Implement ball drawing with radial gradients for 3D effect
- [ ] Implement selected tube glow effect
- [ ] Implement lifted ball rendering (when tube selected)
- [ ] Implement top bar UI (level number, move count)
- [ ] Add resize handler for responsive canvas

## Task 4: Implement Animations
- [ ] Create animation system with requestAnimationFrame loop
- [ ] Implement ball lift animation (12px rise, 150ms)
- [ ] Implement ball drop animation (source to destination, 200ms)
- [ ] Implement tube shake animation for invalid moves
- [ ] Implement win celebration with pulsing tubes
- [ ] Implement confetti particle system for win state

## Task 5: Implement Sound System
- [ ] Initialize Web Audio API context
- [ ] Implement ball click sound (440Hz, 80ms beep)
- [ ] Implement ball drop sound (180Hz, 150ms plop with decay)
- [ ] Implement invalid move sound (100Hz, 200ms buzz)
- [ ] Implement win sound (C-E-G-C chime sequence)
- [ ] Implement undo sound (300→200Hz sweep)
- [ ] Add sound toggle functionality

## Task 6: Implement Input Handling
- [ ] Add mouse click event listeners (mousedown)
- [ ] Add touch event listeners (touchstart, touchend)
- [ ] Implement coordinate conversion (screen to canvas)
- [ ] Implement tube hit detection
- [ ] Handle input for game controls (undo, new game, hint)

## Task 7: Implement localStorage Persistence
- [ ] Create Storage utility object
- [ ] Implement save/load for current level progress
- [ ] Implement save/load for best move counts per level
- [ ] Implement save/load for sound preference
- [ ] Implement daily streak tracking
- [ ] Add last played date tracking

## Task 8: Implement Main Menu Screen
- [ ] Create main menu HTML structure
- [ ] Add colorful "ChromeSort" title (each letter different color)
- [ ] Add Play button with styling
- [ ] Add sound toggle icon
- [ ] Implement animated background with falling balls
- [ ] Add screen navigation logic

## Task 9: Implement Level Select Screen
- [ ] Create level select HTML structure
- [ ] Generate level button grid (3 columns)
- [ ] Show star ratings for completed levels
- [ ] Show lock icons for locked levels
- [ ] Implement vertical scrolling for many levels
- [ ] Add back navigation to main menu

## Task 10: Implement Game Screen
- [ ] Create game screen HTML structure
- [ ] Add canvas element for game rendering
- [ ] Add Undo button
- [ ] Add New Game button
- [ ] Add Hint button
- [ ] Add ad placeholder banner (320×50px at bottom)
- [ ] Add back button to level select

## Task 11: Implement Win Screen
- [ ] Create win overlay HTML structure
- [ ] Add "Level Complete!" text with scale animation
- [ ] Implement star display (1-3 stars based on moves)
- [ ] Show move count
- [ ] Add "Next Level" button
- [ ] Add "Play Again" button
- [ ] Calculate and display star rating

## Task 12: Implement Hint System
- [ ] Create hint finding algorithm (greedy best move)
- [ ] Implement move evaluation scoring
- [ ] Add visual highlight for hint (source and destination tubes)
- [ ] Add hint button tooltip "Watch ad for hint"

## Task 13: Implement Monetization Placeholders
- [ ] Add "Watch ad for hint" tooltip to hint button
- [ ] Implement "Stuck?" detection (10+ undos)
- [ ] Add "Add a tube" button when stuck
- [ ] Style ad placeholder banner at bottom
- [ ] Add TODO comment for interstitial ad trigger

## Task 14: Implement Procedural Level Generation (Level 11+)
- [ ] Create reverse-shuffle algorithm starting from solved state
- [ ] Implement random move selection for shuffling
- [ ] Increase shuffle complexity with level number
- [ ] Store seed for reproducibility
- [ ] Ensure generated levels are always solvable

## Task 15: Testing and Polish
- [ ] Test on Chrome mobile (Android)
- [ ] Test on Safari mobile (iOS)
- [ ] Verify no console errors
- [ ] Check touch target sizes (minimum 44px)
- [ ] Test window resize handling
- [ ] Verify localStorage persistence across sessions
- [ ] Performance test for smooth animations
