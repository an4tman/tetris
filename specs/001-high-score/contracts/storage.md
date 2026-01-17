# Service Contract: Storage

**Feature**: 001-high-score
**Type**: Storage Service
**Location**: `src/services/storage.ts`

## Interface

```typescript
// Constants
const STORAGE_KEY = 'tetris_leaderboard';

// Functions
function loadScores(): ScoreEntry[];
function saveScores(entries: ScoreEntry[]): boolean;
function clearScores(): void;
function isScoreEntry(obj: unknown): obj is ScoreEntry;
function validateScores(data: unknown): data is ScoreEntry[];
```

## Functions

### `loadScores(): ScoreEntry[]`

Loads and validates score entries from localStorage.

**Returns**: Array of valid ScoreEntry objects

**Behavior**:
1. Reads from localStorage using STORAGE_KEY
2. Parses JSON
3. Validates each entry with isScoreEntry
4. Returns valid entries only
5. Returns empty array on any error

**Error Handling**:
| Error | Behavior |
|-------|----------|
| Key not found | Returns `[]` |
| Invalid JSON | Returns `[]` |
| Validation fails | Returns `[]` |
| localStorage unavailable | Returns `[]` |

### `saveScores(entries: ScoreEntry[]): boolean`

Persists score entries to localStorage.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| entries | ScoreEntry[] | Entries to save |

**Returns**: `true` if save succeeded

**Behavior**:
1. Serializes entries to JSON
2. Writes to localStorage using STORAGE_KEY
3. Returns success status

**Error Handling**:
| Error | Behavior |
|-------|----------|
| Quota exceeded | Returns `false` |
| Private browsing | Returns `false` |
| Serialization error | Returns `false` |

### `clearScores(): void`

Removes all score data from localStorage.

**Behavior**:
1. Removes STORAGE_KEY from localStorage
2. Silently ignores errors

### `isScoreEntry(obj: unknown): obj is ScoreEntry`

Type guard for ScoreEntry validation.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| obj | unknown | Object to validate |

**Returns**: `true` if object is valid ScoreEntry

**Validation Rules**:
- `name`: string, 1-15 chars after trim
- `score`: number, >= 0, integer
- `level`: number, >= 1, integer
- `timestamp`: number, > 0

### `validateScores(data: unknown): data is ScoreEntry[]`

Type guard for array of ScoreEntry.

**Parameters**:
| Name | Type | Description |
|------|------|-------------|
| data | unknown | Data to validate |

**Returns**: `true` if data is valid ScoreEntry array

**Validation Rules**:
- Must be an array
- Each element must pass isScoreEntry
- Maximum 10 entries (truncates if more)

## Testing Contract

| Scenario | Input | Expected Output |
|----------|-------|-----------------|
| Load empty storage | (no key) | `[]` |
| Load valid data | Valid JSON array | Parsed entries |
| Load corrupted JSON | `"not json"` | `[]` |
| Load partial valid | Mix valid/invalid | Valid entries only |
| Save entries | Valid array | `true` |
| Save over quota | Large array | `false` |
| Clear storage | (any state) | Key removed |
| Validate valid entry | `{name:"A",score:1,level:1,timestamp:1}` | `true` |
| Validate missing field | `{name:"A",score:1}` | `false` |
| Validate wrong type | `{name:123,score:"hi"}` | `false` |
