# Snake Game

A classic Snake game implemented in vanilla JavaScript, HTML, and CSS. The snake moves around a grid, eating food to grow longer while avoiding collisions with itself.

## Features

- **Classic Gameplay**: Traditional snake mechanics with wrap-around edges
- **Responsive Controls**: Arrow key navigation with smooth movement
- **Progressive Difficulty**: Game speed increases as your score grows
- **Score Tracking**: Real-time score display
- **Pause Functionality**: Pause and resume gameplay at any time
- **Clean UI**: Minimalist design with dark theme

## How to Play

1. Click the **Start** button to begin the game
2. Use the **arrow keys** to control the snake's direction:
   - ↑ Up Arrow: Move up
   - ↓ Down Arrow: Move down
   - ← Left Arrow: Move left
   - → Right Arrow: Move right
3. Eat the red food squares to grow your snake and increase your score
4. Avoid running into your own body - game over if you collide!
5. The snake wraps around the edges of the playing field
6. Use the **Pause** button to pause/resume gameplay

## Game Rules

- The snake starts with 3 segments and moves automatically
- Eating food increases your score by 1 and makes the snake grow by 1 segment
- Game speed increases every time you eat food (minimum speed: 10ms)
- The game ends when the snake collides with itself
- You cannot reverse direction directly (no immediate 180° turns)

## Technical Details

### Files Structure
```
├── index.html    # Main HTML structure
├── main.js       # Game logic and mechanics
└── style.css     # Visual styling and layout
```

### Game Mechanics

- **Grid Size**: 30x30 cells (900 total cells)
- **Initial Speed**: 200ms per move
- **Speed Increment**: -2ms per food eaten (faster gameplay)
- **Wrap-around**: Snake teleports to opposite edge when hitting boundaries
- **Collision Detection**: Checks if new head position overlaps with existing snake segments

### Code Architecture

The game is built with clean separation of concerns:

- **Utility Functions**: Random food generation, position wrapping, collision detection
- **Game Mechanics**: Snake movement, food consumption, score management
- **Rendering**: DOM manipulation for visual updates
- **Controls**: Keyboard input handling and UI button interactions
- **Game Loop**: Main update cycle managing game state

### Browser Compatibility

Works in all modern browsers that support:
- ES6+ JavaScript features
- CSS Grid Layout
- DOM manipulation APIs

## Running the Game

Simply open `index.html` in any modern web browser. No server or build process required - it's pure client-side JavaScript!

## Development

To modify the game:

1. **Grid Size**: Change `GRID_SIZE` constant in `main.js`
2. **Colors**: Modify CSS custom properties in `:root` selector
3. **Speed**: Adjust initial `speed` value in `startGame()` function
4. **Controls**: Add new key mappings in `handleKey()` function

## Future Enhancements

Potential improvements could include:
- High score persistence (localStorage)
- Sound effects
- Mobile touch controls
- Different difficulty levels
- Multiple food types with different effects
- Obstacles or maze elements

---

Enjoy the game! 🐍