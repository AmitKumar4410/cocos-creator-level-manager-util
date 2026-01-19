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