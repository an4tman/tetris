# Hook Contract: useLeaderboard

**Feature**: 001-high-score
**Type**: React Custom Hook
**Location**: `src/hooks/useLeaderboard.ts`

## Interface

```typescript
interface UseLeaderboardReturn {
  // State
  entries: readonly ScoreEntry[];
  isLoading: boolean;

  // Derived state
  qualifies: (score: number) => boolean;
  getPosition: (score: number) => number | null;

  // Actions
  addEntry: (name: string, score: number, level: number) => boolean;
  clearAll: () => void;
}

function useLeaderboard(): UseLeaderboardReturn;
```

## Methods

### `entries: readonly ScoreEntry[]`

Current leaderboard entries, sorted by score descending.

**Behavior**:
- Returns empty array if no scores saved
- Returns empty array if storage data is corrupted
- Maximum 10 entries

### `isLoading: boolean`

Indicates if initial data load is in progress.

**Behavior**:
- `true` during initial mount until localStorage is read
- `false` after initial load completes

### `qualifies(score: number): boolean`

Determines if a score would make the leaderboard.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| score | number | Score to check |

**Returns**: `true` if score would enter top 10

**Logic**:
```
if entries.length < 10 → true
if score > entries[9].score → true
else → false
```

### `getPosition(score: number): number | null`

Returns the position a score would achieve (1-10).

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| score | number | Score to check |

**Returns**: Position 1-10, or `null` if doesn't qualify

### `addEntry(name: string, score: number, level: number): boolean`

Adds a new score entry to the leaderboard.

**Parameters**:
| Name | Type | Constraints | Description |
|------|------|-------------|-------------|
| name | string | 1-15 chars | Player name |
| score | number | >= 0 | Final score |
| level | number | >= 1 | Level reached |

**Returns**: `true` if save succeeded, `false` if storage failed

**Behavior**:
1. Validates name (trims, checks length)
2. Creates ScoreEntry with current timestamp
3. Inserts into entries maintaining sort order
4. Trims to 10 entries if exceeded
5. Persists to localStorage

**Error Handling**:
- Invalid name → uses DEFAULT_NAME ("AAA")
- Storage quota exceeded → returns `false`

### `clearAll(): void`

Removes all entries from the leaderboard.

**Behavior**:
1. Sets entries to empty array
2. Removes key from localStorage

## Usage Examples

```typescript
// In Game component
const { entries, qualifies, addEntry } = useLeaderboard();

// Check on game over
if (gameState.isGameOver && qualifies(gameState.score)) {
  setShowNameModal(true);
}

// Save score
const handleNameSubmit = (name: string) => {
  const success = addEntry(name, gameState.score, gameState.level);
  if (!success) {
    console.warn('Failed to save score');
  }
  setShowNameModal(false);
};

// Display leaderboard
<Leaderboard entries={entries} />
```

## Testing Contract

| Scenario | Input | Expected Output |
|----------|-------|-----------------|
| Empty leaderboard | `qualifies(100)` | `true` |
| Full leaderboard, high score | `qualifies(highestScore + 1)` | `true` |
| Full leaderboard, low score | `qualifies(lowestScore - 1)` | `false` |
| Add valid entry | `addEntry("ACE", 1000, 5)` | `true`, entries updated |
| Add with empty name | `addEntry("", 1000, 5)` | Uses "AAA", returns `true` |
| Clear all | `clearAll()` | entries = [] |
| Corrupted storage | (simulated) | entries = [], no crash |
