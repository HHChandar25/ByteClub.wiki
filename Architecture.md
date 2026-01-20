The project uses a modular three-layer architecture:

`/entities      -> Game objects (Player, Pushable, CommandBlock, Obstacles)`

`/systems       -> Game systems (Grid, InputHandler, LevelManager)`

`/effects       -> Visual effects (ElectricityEffect)`

`/Game.ts       -> Core game loop and main logic`

`/Renderer.ts   -> Drawing engine`

`/AssetLoader.ts-> Asset management`


**Game**: Main controller for updates, rendering, and level logic.

**Grid**: Handles tiles, positions, and walkable rules.

**Renderer**: Draws the grid, sprites, and effects.

**InputHandler**: Captures keyboard input.

**LevelManager**: Loads level data and tracks progress.