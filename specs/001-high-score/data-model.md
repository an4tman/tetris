# Data Model: High Score System

**Feature**: 001-high-score
**Date**: 2025-01-17

## Entities

### ScoreEntry

Represents a single high score record on the leaderboard.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| name | string | 1-15 chars, trimmed, non-empty | Player-provided name |
| score | number | >= 0, integer | Final game score |
| level | number | >= 1, integer | Level reached when game ended |
| timestamp | number | Unix epoch ms | When score was achieved |

**Validation Rules**:
- `name`: Must be 1-15 characters after trimming whitespace
- `score`: Must be non-negative integer
- `level`: Must be positive integer (minimum 1)
- `timestamp`: Must be valid Unix timestamp in milliseconds

**Example**:
```json
{
  "name": "ACE",
  "score": 15000,
  "level": 8,
  "timestamp": 1705520400000
}
```

### Leaderboard

An ordered collection of ScoreEntry records.

| Property | Type | Constraints | Description |
|----------|------|-------------|-------------|
| entries | ScoreEntry[] | Max 10 items | Sorted by score desc, timestamp asc |

**Invariants**:
- Maximum 10 entries
- Sorted by score (descending), then by timestamp (ascending) for ties
- No duplicate entries (each save creates a new entry)

**Storage Key**: `tetris_leaderboard`

**Storage Format**: JSON-serialized array of ScoreEntry objects

## State Transitions

### Score Qualification Check

```
Game Over
    │
    ▼
┌─────────────────────────┐
│ Get current leaderboard │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────────────────┐
│ entries.length < 10?                │──Yes──▶ QUALIFIES
│ OR score > entries[9].score?        │
└───────────┬─────────────────────────┘
            │ No
            ▼
      DOES NOT QUALIFY
```

### Save Score Flow

```
Score Qualifies
    │
    ▼
┌──────────────────┐
│ Show Name Modal  │
└────────┬─────────┘
         │
         ▼
┌──────────────────────────┐
│ User enters name         │
│ (or uses default "AAA")  │
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────────┐
│ Create ScoreEntry        │
│ timestamp = Date.now()   │
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────────┐
│ Insert into entries      │
│ Sort by score desc       │
│ Trim to 10 entries       │
└────────┬─────────────────┘
         │
         ▼
┌──────────────────────────┐
│ Persist to localStorage  │
└──────────────────────────┘
```

### Clear Leaderboard Flow

```
User requests clear
    │
    ▼
┌─────────────────────┐
│ Show confirmation   │
│ dialog              │
└────────┬────────────┘
         │
    ┌────┴────┐
    │         │
 Confirm   Cancel
    │         │
    ▼         ▼
┌─────────┐  (no action)
│ entries │
│ = []    │
└────┬────┘
     │
     ▼
┌─────────────────────────┐
│ Persist to localStorage │
└─────────────────────────┘
```

## Relationships

```
┌─────────────┐         ┌─────────────────┐
│  GameState  │         │   Leaderboard   │
│  (existing) │         │                 │
├─────────────┤         ├─────────────────┤
│ score       │────────▶│ qualifies()     │
│ level       │         │ addEntry()      │
│ isGameOver  │         │ getEntries()    │
└─────────────┘         │ clear()         │
                        └─────────────────┘
                               │
                               │ contains
                               ▼
                        ┌─────────────────┐
                        │   ScoreEntry    │
                        ├─────────────────┤
                        │ name            │
                        │ score           │
                        │ level           │
                        │ timestamp       │
                        └─────────────────┘
```

## TypeScript Definitions

```typescript
// src/types/leaderboard.ts

export interface ScoreEntry {
  readonly name: string;
  readonly score: number;
  readonly level: number;
  readonly timestamp: number;
}

export interface Leaderboard {
  readonly entries: readonly ScoreEntry[];
}

// Validation helpers
export const MAX_ENTRIES = 10;
export const MAX_NAME_LENGTH = 15;
export const MIN_NAME_LENGTH = 1;
export const DEFAULT_NAME = 'AAA';
```
