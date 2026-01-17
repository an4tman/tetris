# Research: High Score System

**Feature**: 001-high-score
**Date**: 2025-01-17

## Research Topics

### 1. localStorage Best Practices in React

**Decision**: Use a custom hook with JSON serialization and error handling

**Rationale**:
- localStorage is synchronous but fast enough for small data (<5KB)
- JSON.parse/stringify handles serialization
- Error handling needed for quota exceeded and corrupted data
- Custom hook encapsulates logic and enables testing

**Alternatives Considered**:
| Alternative | Why Rejected |
|-------------|--------------|
| IndexedDB | Overkill for 10 entries, adds complexity |
| react-use useLocalStorage | External dependency, constitution prefers minimal deps |
| Context + Provider | Unnecessary abstraction for single-use case |

**Implementation Pattern**:
```typescript
// Read with fallback
const getScores = (): ScoreEntry[] => {
  try {
    const data = localStorage.getItem(STORAGE_KEY);
    if (!data) return [];
    const parsed = JSON.parse(data);
    return validateScores(parsed) ? parsed : [];
  } catch {
    return []; // Graceful degradation
  }
};

// Write with validation
const saveScores = (scores: ScoreEntry[]): boolean => {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(scores));
    return true;
  } catch {
    return false; // Quota exceeded or private browsing
  }
};
```

### 2. Vitest Setup for React + Vite

**Decision**: Add Vitest with React Testing Library and jsdom

**Rationale**:
- Vitest is the recommended testing framework for Vite projects
- Native ESM support, shares Vite config
- React Testing Library for component testing
- jsdom for DOM simulation including localStorage

**Dependencies to Add**:
```json
{
  "devDependencies": {
    "vitest": "^2.0.0",
    "@testing-library/react": "^14.0.0",
    "@testing-library/jest-dom": "^6.0.0",
    "jsdom": "^24.0.0"
  }
}
```

**Configuration** (vite.config.ts):
```typescript
/// <reference types="vitest" />
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './tests/setup.ts',
  },
});
```

### 3. Leaderboard Data Validation

**Decision**: Runtime validation with type guards

**Rationale**:
- localStorage can contain corrupted or tampered data
- Type guards provide runtime safety without external libs
- Fail gracefully to empty state on invalid data

**Validation Strategy**:
```typescript
const isScoreEntry = (obj: unknown): obj is ScoreEntry => {
  return (
    typeof obj === 'object' &&
    obj !== null &&
    typeof (obj as ScoreEntry).name === 'string' &&
    typeof (obj as ScoreEntry).score === 'number' &&
    typeof (obj as ScoreEntry).level === 'number' &&
    typeof (obj as ScoreEntry).timestamp === 'number'
  );
};

const validateScores = (data: unknown): data is ScoreEntry[] => {
  return Array.isArray(data) && data.every(isScoreEntry);
};
```

### 4. Name Entry UX Pattern

**Decision**: Modal overlay with auto-focus input

**Rationale**:
- Modal prevents accidental game restart during name entry
- Auto-focus enables immediate typing
- Escape key dismisses without saving (uses default name)
- Enter key confirms

**Keyboard Flow**:
1. Game over triggers modal (if score qualifies)
2. Input auto-focused, placeholder shows "AAA" default
3. Enter → save with entered name
4. Escape → save with default name "AAA"
5. Max 15 chars enforced by maxLength attribute

### 5. Leaderboard Sound Effects

**Decision**: Extend existing soundManager with two new sounds

**Rationale**:
- Consistent with existing sound pattern (Web Audio API synthesis)
- Two sounds: "high score achieved" (celebratory) and "score saved" (confirmation)
- No external audio files per constitution

**New Sounds**:
| Sound | Trigger | Character |
|-------|---------|-----------|
| highScore | Score qualifies for leaderboard | Ascending triumphant tones |
| scoreSaved | Name confirmed, score persisted | Short confirmation beep |

## Resolved Clarifications

No NEEDS CLARIFICATION items from Technical Context.

## Open Questions

None - all technical decisions made.

## Next Steps

1. Proceed to Phase 1: Data Model
2. Define ScoreEntry and Leaderboard types
3. Generate internal API contracts for useLeaderboard hook
