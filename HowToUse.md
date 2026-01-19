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