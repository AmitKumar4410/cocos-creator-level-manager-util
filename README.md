# cc-level-manager-util

A utility for Cocos Creator to manage loading, caching, and retrieval of level data.

# Install via Download 
1.  **Get the Library:**
    Download the **`level-manager-util-[version].tgz`** file provided.

2.  **Add to Project:**
    Place the `.tgz` file inside your project folder (e.g., create a `libs` folder).
    
    ```text
    MyGameProject/
    ├── assets/
    ├── libs/
    │   └── level-manager-util-[version].tgz  <-- Put file here
    └── package.json
    ```

3.  **Install:**
    Run this command in your terminal:

    ```bash
    npm install ./libs/cc-level-manager-util-[version].tgz
    ```
# Install via GIT 
This method allows you to use standard imports without manual file copying or path configuration.

1.  Go to the **[Releases](../../releases)** page.
2.  Right-click the **`level-manager-util-[version].tgz`** file and choose **"Copy Link Address"**.
3.  Open your project terminal and run:

```bash
# Replace the URL below with the link you just copied
npm install https://github.com/AmitKumar4410/cocos-creator-level-manager-util/releases/download/[version]/cc-level-manager-util-[version].tgz
```

## How to Use

### 1. Project Setup

1.  Place your level data JSON files in a folder within Cocos Creator's `resources` bundle. For example, `resources/levels-json/`.
2.  The level files should be named sequentially, e.g., `Levels1.json`, `Levels2.json`, etc.

**Example JSON Structure (`Levels1.json`):**

```json
{
  "level1": {
    "1": { // sub-level
      "time": 30,
      "moves": 10
    },
    "2": {// sub-level
      "time": 45,
      "moves": 15
    }
  }
}
```

### 2. Basic Usage

Import the `LevelManager` and start using it.

```typescript
import { LevelManager } from 'cc-level-manager-util'; // Or the path to your LevelManager.ts file

// Optional: If your level files are not in 'resources/levels-json' or are not named 'Levels'
// LevelManager.setLevelPathandFileName('my-levels', 'LevelData');

class GameController extends Component {

    async start() {
        const currentLevel = 1;
        const currentSubLevel = 1;

        // Load the initial level
        await LevelManager.loadLevels(currentLevel);

        // Get the data for the current level and sublevel
        const levelData = LevelManager.getLevelData(currentLevel, currentSubLevel);
        if (levelData) {
            console.log(`Time: ${levelData.time}, Moves: ${levelData.moves}`);
        }

        // Get the maximum number of sublevels for the current level
        const maxSubLevels = LevelManager.getMaxSubLevel(currentLevel);
        console.log(`Max sublevels in level ${currentLevel}: ${maxSubLevels}`);
    }

    async goToNextLevel(currentLevel: number, currentSubLevel: number) {
        const { nextLevel, nextSubLevel, hasNext } = await LevelManager.getNextLevelInfo(currentLevel, currentSubLevel);

        if (hasNext) {
            console.log(`Moving to Level: ${nextLevel}, Sub-level: ${nextSubLevel}`);
            // The next level's data will be preloaded automatically.
            // If the next level was not preloaded, getNextLevelInfo will load it.
            const nextLevelData = LevelManager.getLevelData(nextLevel, nextSubLevel);
            // ... use nextLevelData
        } else {
            console.log("You've completed all the levels!");
        }
    }
}
```

## API Reference

The `LevelManager` provides the following static methods:

### `setLevelPathandFileName(path?: string, fileName?: string): void`

Sets the base path and file name for loading level files. Call this before any other `LevelManager` methods if your configuration is different from the default.

-   **`path`**: The path within the `resources` bundle. **Default:** `'levels-json'`.
-   **`fileName`**: The base name of the level files. **Default:** `'Levels'`.

### `loadLevels(levelNum: number): Promise<void>`

Asynchronously loads a specific level file and caches it. It also preloads the next level (`levelNum + 1`) and unloads levels that are no longer needed to manage memory.

### `getLevelData(level: number, sublevel: number): any | null`

Retrieves the data for a specific level and sublevel from the cache. Returns `null` if the level is not loaded or the sublevel does not exist.

### `getMaxSubLevel(level: number): number`

Returns the maximum number of sublevels for a given level. Returns `0` if the level is not loaded.

### `getNextLevelInfo(currentLevel: number, currentSubLevel: number): Promise<{ nextLevel: number, nextSubLevel: number, hasNext: boolean }>`

Calculates the next level and sublevel. If moving to a new level, it will automatically try to load that level's data.

-   Returns an object with `nextLevel`, `nextSubLevel`, and a `hasNext` boolean.
-   `hasNext` will be `false` if there are no more levels to play.