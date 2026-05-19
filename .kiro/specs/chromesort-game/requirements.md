# ChromeSort - Ball Sort Puzzle Game Requirements

## Requirement 1: Core Game Engine
### User Story
As a player, I want to move colored balls between tubes following sorting rules so that I can organize all balls by color to win the level.

### Acceptance Criteria
- Game displays N tubes (6-9 depending on level) each capable of holding exactly 4 balls
- Player can tap/click a source tube to select it (visual highlight with glow)
- Player can tap/click a destination tube to move the top ball from selected tube
- Move is valid only if destination is empty OR destination top ball matches source top ball color AND destination has less than 4 balls
- Player can tap selected tube again to deselect
- Win condition: Every non-empty tube contains balls of only one color
- Supports both mouse click and touch events

## Requirement 2: Visual Design & Rendering
### User Story
As a player, I want a visually appealing game with smooth graphics so that I can enjoy playing the puzzle.

### Acceptance Criteria
- HTML5 Canvas rendering for game elements
- 10 distinct ball colors with 3D gradient effect (Red, Blue, Green, Yellow, Purple, Orange, Pink, Teal, Brown, Gray)
- Dark navy background (#1A1A2E)
- Tubes are rounded rectangles with dark fill (#16213E) and border (#0F3460)
- Selected tube has glowing red border (#E94560) with box-shadow
- Top bar shows level number (left) and move count (right)
- Buttons are rounded pill shapes with semi-transparent white
- Responsive portrait layout: tubes in 2 rows (3+3, 4+3, or 4+4 based on count)
- Canvas scales to screen width, max 420px, centered

## Requirement 3: Animations
### User Story
As a player, I want smooth animations for ball movements so that the game feels polished and responsive.

### Acceptance Criteria
- Ball lift: When tube selected, top ball rises 12px upward (150ms ease)
- Ball drop: Ball slides from source to destination (200ms ease-in-out)
- Win celebration: All tubes pulse with white glow, confetti particles rain down (canvas-drawn)
- Invalid move: Source tube shakes horizontally (CSS keyframe, 300ms)

## Requirement 4: Level System
### User Story
As a player, I want to progress through increasingly difficult levels so that I can challenge myself.

### Acceptance Criteria
- 10 pre-designed levels with increasing difficulty
- Levels 1-10 use handcrafted tube configurations
- Level 11+ generates random solvable puzzles programmatically
- Level data stored as array of tubes, each tube is array of color indices (bottom to top)
- Tube counts: Levels 1-10 (6 tubes), Levels 4-5 (7 tubes), Levels 6-10 (8-9 tubes)

## Requirement 5: Game Controls & Buttons
### User Story
As a player, I want intuitive controls and helpful buttons so that I can play comfortably and recover from mistakes.

### Acceptance Criteria
- Undo button: Reverses last move, unlimited and free
- New Game button: Restarts current level with fresh layout
- Next Level button: Appears only on win screen
- Hint button: Highlights the best next move (free, with placeholder for future ad)
- All buttons always visible during gameplay (except Next Level)

## Requirement 6: Sound System
### User Story
As a player, I want audio feedback for my actions so that the game feels more engaging.

### Acceptance Criteria
- Ball click: short high-pitched beep (440Hz, 80ms)
- Ball drop: satisfying plop (180Hz, 150ms with decay)
- Invalid move: low buzz (100Hz, 200ms)
- Win: ascending chime sequence (C-E-G-C, 100ms each)
- Undo: reverse pop (300→200Hz sweep, 100ms)
- All sounds generated via Web Audio API (no audio files)
- Sound toggle with preference saved to localStorage

## Requirement 7: Persistence & Progress
### User Story
As a player, I want my progress saved so that I can continue where I left off.

### Acceptance Criteria
- localStorage saves: current level reached, best move count per level, sound preference
- Daily streak tracking (consecutive play days)
- Last played date stored

## Requirement 8: Screens & Navigation
### User Story
As a player, I want clear menus and screens so that I can navigate the game easily.

### Acceptance Criteria
- Main Menu: Title "ChromeSort" with colorful letters, Play button, Sound toggle, animated background
- Level Select: Scrollable grid (3 columns), shows star ratings for completed, lock icon for locked
- Game Screen: Canvas with tubes, UI buttons, ad placeholder banner at bottom
- Win Screen: Overlay with "Level Complete!", star rating (1-3), move count, Next Level and Play Again buttons

## Requirement 9: Star Rating System
### User Story
As a player, I want to earn star ratings based on my performance so that I have goals to achieve.

### Acceptance Criteria
- 3 stars: solved in ≤ optimal moves × 1.2
- 2 stars: solved in ≤ optimal moves × 2
- 1 star: any other completion
- Stars displayed on level select for completed levels

## Requirement 10: Monetization Placeholders
### User Story
As a developer, I want ad placeholders integrated so that monetization can be added later.

### Acceptance Criteria
- Hint button shows "Watch ad for hint" tooltip (hint works free for now)
- "Stuck?" button appears after 10+ undos offering to add a tube (works free for now)
- Banner ad placeholder: 320×50px div at bottom with "Ad placeholder" text
- Code comment for interstitial trigger after every 3rd level

## Requirement 11: Technical Requirements
### User Story
As a user, I want the game to work smoothly on my mobile device.

### Acceptance Criteria
- Single index.html file with embedded CSS and JavaScript
- No external dependencies or CDN links
- Works on Chrome mobile (Android) and Safari mobile (iOS)
- Touch events: touchstart, touchend support
- No console errors
- Loads in under 2 seconds on 3G
- Minimum 44px touch targets for balls/tubes
- Auto-resizes on window resize/orientation change
- Portrait orientation only
