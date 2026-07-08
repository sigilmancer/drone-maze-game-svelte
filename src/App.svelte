<script lang="ts">
    import { onMount } from 'svelte';

    const GRID_SIZE = 11; // Must be odd for this specific wall-carving algorithm!
    
    // 0 = Wall, 1 = Empty/Walkable Room, 2 = Treasure Room
    let grid = Array(GRID_SIZE).fill(null).map(() => Array(GRID_SIZE).fill(0));
    
    let droneX = 1;
    let droneY = 1;
    let treasureX = 1;
    let treasureY = 1;

        // Helper directions for generating the maze: [X shift, Y shift]
    const dirs = [
        [0, -2],  // North
        [2, 0],   // East
        [0, 2],   // South
        [-2, 0]   // West
    ];

    function generateMaze() {
        // 1. Reset everything to solid walls (0)
        grid = Array(GRID_SIZE).fill(null).map(() => Array(GRID_SIZE).fill(0));
        
        // 2. Choose a starting point for carving paths
        const startX = 1;
        const startY = 1;
        grid[startY][startX] = 1;

        const stack: [number, number][] = [[startX, startY]];

        while (stack.length > 0) {
            const [cx, cy] = stack[stack.length - 1];
            
            // Find all unvisited neighbours that are 2 steps away
            const unvisitedNeighbours: [number, number, number, number][] = [];
            
            for (const [dx, dy] of dirs) {
                const nx = cx + dx;
                const ny = cy + dy;
                
                if (nx > 0 && nx < GRID_SIZE - 1 && ny > 0 && ny < GRID_SIZE - 1) {
                    if (grid[ny][nx] === 0) {
                        unvisitedNeighbours.push([nx, ny, cx + dx / 2, cy + dy / 2]);
                    }
                }
            }

            if (unvisitedNeighbours.length > 0) {
                // Pick a random unvisited neighbour
                const randomIndex = Math.floor(Math.random() * unvisitedNeighbours.length);
                const [nx, ny, wallX, wallY] = unvisitedNeighbours[randomIndex];
                
                // Carve a path through the wall to the neighbour
                grid[wallY][wallX] = 1;
                grid[ny][nx] = 1;
                
                stack.push([nx, ny]);
            } else {
                // Dead end found, backtrack!
                stack.pop();
            }
        }

        // 3. Position the drone at the start position
        droneX = 1;
        droneY = 1;

        // 4. Place the treasure randomly in a walkable room far away from the start
        let placedTreasure = false;
        while (!placedTreasure) {
            const rx = Math.floor(Math.random() * (GRID_SIZE - 2)) + 1;
            const ry = Math.floor(Math.random() * (GRID_SIZE - 2)) + 1;
            
            // Ensure it's a valid room and not right on top of the drone
            if (grid[ry][rx] === 1 && (rx !== 1 || ry !== 1)) {
                grid[ry][rx] = 2;
                treasureX = rx;
                treasureY = ry;
                placedTreasure = true;
            }
        }
    }

    // Manual movement for user testing
    function moveDrone(dx: number, dy: number) {
        const nextX = droneX + dx;
        const nextY = droneY + dy;

        if (nextX >= 0 && nextX < GRID_SIZE && nextY >= 0 && nextY < GRID_SIZE) {
            if (grid[nextY][nextX] > 0) {
                droneX = nextX;
                droneY = nextY;
                
                if (grid[droneY][droneX] === 2) {
                    alert("🎉 You manualy found the treasure!");
                }
            }
        }
    }

    // Generate the maze automatically when the browser window loads
    onMount(() => {
        generateMaze();
    });

    let isExploring = false;
    let visitedSet = new Set<string>();
    let stepDelayMs = 150; // Milliseconds per step. Lower = faster!

    // A helper function to create a pause so we can watch the drone move
    const sleep = (ms: number) => new Promise(resolve => setTimeout(resolve, ms));

    // The core recursive traversal algorithm
    async function startAutoPilot() {
        if (isExploring) return; // Prevent double clicking
        isExploring = true;
        visitedSet.clear();
        
        // Reset drone to the starting position
        droneX = 1;
        droneY = 1;

        console.log("Auto-pilot activated...");
        const found = await autoExplore(droneX, droneY);
        
        isExploring = false;
        if (found) {
            alert("🛸 The automated drone successfully found the treasure!");
        } else {
            alert("❌ Search complete. No treasure found in this labyrinth.");
        }
    }

    async function autoExplore(cx: number, cy: number): Promise<boolean> {
        // 1. Check if the current room contains the gold
        if (grid[cy][cx] === 2) {
            return true;
        }

        // 2. Mark this room as visited in our internal notebook
        const currentKey = `${cx},${cy}`;
        visitedSet.add(currentKey);

        // 3. Look at all 4 directions sequentially (North, East, South, West)
        // Standard 2D directions: [dx, dy]
        const north: [number, number] = [0, -1];
        const east: [number, number] = [1, 0];
        const south: [number, number] = [0, 1];
        const west: [number, number] = [-1, 0];

        const checkDirs = [north, east, south, west];

        for (const [dx, dy] of checkDirs) {
            const nx = cx + dx;
            const ny = cy + dy;

            // Check boundaries and see if it's an accessible room (not a solid wall 0)
            if (nx >= 0 && nx < GRID_SIZE && ny >= 0 && ny < GRID_SIZE && grid[ny][nx] > 0) {
                const nextKey = `${nx},${ny}`;

                // Only step forward if the drone hasn't explored this room yet
                if (!visitedSet.has(nextKey)) {
                    
                    // Move the UI state so you can see it on your monitor
                    droneX = nx;
                    droneY = ny;
                    
                    // Pause the script execution for a fraction of a second so human eyes can track it
                    await sleep(stepDelayMs);

                    // Recurse! Dive deeper down this hallway
                    if (await autoExplore(nx, ny)) {
                        return true; // Found treasure deeper in the tree!
                    }

                    // BACKTRACK: Hit a dead end. Fly the drone backward.
                    droneX = cx;
                    droneY = cy;
                    await sleep(stepDelayMs);
                }
            }
        }

        return false; // This specific branch was a bust
    }

</script>


<main class="game-container">
    <h2>🛸 Drone Maze Visualiser 🛸</h2>
    
    <div style="margin-bottom: 20px;">
        <button on:click={generateMaze} style="background-color: #28a745;">🎲 Generate Random Maze</button>
    </div>
        <div style="margin-bottom: 20px; display: flex; gap: 10px;">
      
        <button on:click={startAutoPilot} style="background-color: #ffc107; color: #1a1a1a;" disabled={isExploring}>
            {isExploring ? '🤖 Drone Searching...' : '⚡ Start Auto-Pilot'}
        </button>
    </div>

    <div class="info-panel">
        <p>Drone Location: <strong>({droneX}, {droneY})</strong></p>
    </div>

    <!-- The 2D Grid Representation -->
    <div class="grid-board" style="grid-template-columns: repeat({GRID_SIZE}, 1fr);">
        {#each grid as row, y}
            {#each row as cell, x}
                <div class="cell 
                    {cell === 0 ? 'wall' : ''} 
                    {cell === 1 ? 'room' : ''} 
                    {cell === 2 ? 'treasure' : ''}
                    {droneX === x && droneY === y ? 'has-drone' : ''}"
                >
                    {#if droneX === x && droneY === y}
                        🛸
                    {:else if cell === 2}
                        🔋 
                    {:else}
                        <!-- Show coordinates faintly for debugging -->
                        <span class="coord">{x},{y}</span>
                    {/if}
                </div>
            {/each}
        {/each}
    </div>

    <!-- Interactive Testing Controls -->
    <div class="controls">
        <button on:click={() => moveDrone(0, -1)}>▲ North</button>
        <div class="horizontal-controls">
            <button on:click={() => moveDrone(-1, 0)}>◀ West</button>
            <button on:click={() => moveDrone(1, 0)}>East ▶</button>
        </div>
        <button on:click={() => moveDrone(0, 1)}>▼ South</button>
    </div>
</main>

<style>
    :global(body) {
        background-color: #1a1a1a;
        color: #ffffff;
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        margin: 0;
        padding: 20px;
    }

    .game-container {
        display: flex;
        flex-direction: column;
        align-items: center;
        max-width: 600px;
        margin: 0 auto;
    }

    .info-panel {
        margin-bottom: 15px;
        font-size: 1.1rem;
    }

    .grid-board {
        display: grid;
        gap: 4px;
        background-color: #333;
        padding: 10px;
        border-radius: 8px;
        box-shadow: 0 8px 16px rgba(0,0,0,0.5);
    }

    .cell {
        width: 45px;
        height: 45px;
        display: flex;
        align-items: center;
        justify-content: center;
        border-radius: 4px;
        position: relative;
        font-size: 1.5rem;
    }

    .wall { background-color: #2a2a2a; }
    .room { background-color: #4a4a4a; }
    .treasure { background-color: #ffd700; }
    .has-drone { background-color: #007acc; }

    .coord {
        font-size: 0.65rem;
        color: #888;
        position: absolute;
        bottom: 2px;
        right: 2px;
    }

    .controls {
        margin-top: 25px;
        display: flex;
        flex-direction: column;
        align-items: center;
        gap: 8px;
    }

    .horizontal-controls {
        display: flex;
        gap: 20px;
    }

    button {
        background-color: #007acc;
        color: white;
        border: none;
        padding: 10px 20px;
        font-size: 1rem;
        border-radius: 4px;
        cursor: pointer;
        transition: background-color 0.2s;
    }

    button:hover {
        background-color: #005999;
    }
</style>
